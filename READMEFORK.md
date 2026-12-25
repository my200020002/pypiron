# Fork 修改记录

上游：[blackthorn-interstellar/pypiron](https://github.com/blackthorn-interstellar/pypiron) v0.0.33。本文件只记录本 fork 相对上游改了什么、为什么。

## 1. 修复：国内镜像源相对路径解析错误（致命）

**问题**：`--proxy-upstream` 指向北外 / TUNA / 阿里镜像时，包文件一律 503（上游 404）。

**原因**：`src/proxy.rs` 的 `resolve_url()` 无条件拼 `{upstream}/simple/{pkg}/` 作为解析基准，而取索引页用的 `simple_root()` 对以 `/simple` 结尾的上游不再追加。基准多了一层 `/simple/`，索引页里的 `../../packages/...` 相对链接按 RFC 3986 解析后深度错一级（`.../web/simple/packages/...`），上游自然 404。pypi.org 用绝对 URL 所以不受影响。

**修改**：`resolve_url()` 改用 `simple::simple_root()`，与索引页同一基准。对 pypi.org 等标准上游无行为变化。

**测试**：
- 单测：`simple_ending_upstream_resolves_relative_links_at_the_right_depth`
- 黑盒：`tests/test_proxy.py::test_simple_ending_upstream_with_relative_links_serves_files`

## 2. 修复：virtiofs bind mount 下非 root 用户无法写缓存

**问题**：Docker Desktop（Windows 宿主目录 bind mount，virtiofs）下以默认非 root 用户（UID 65532）运行时，wheel 永远落不了盘，报 `Operation not permitted (os error 1)`。

**原因**：virtiofs 对非 root 用户拒绝 `rename(2)` / `link(2)`（EPERM），普通写不受影响。落盘路径全部是 tmp+rename / hard-link，因此全部失败。

**修改**：`src/storage.rs` 新增 `link_or_rename_denied()`（EXDEV / EPERM / EACCES），`write_rename`、`link_atomic`、`put_file`、`put_file_if_absent` 在被拒时回退为 copy+unlink。

**后续（第二层根因）**：修复上面一层后实测仍 503，strace 定位到真正的元凶是 `fchmod(2)` —— Windows 宿主 bind mount（virtiofs/gRPC-FUSE）上 chmod 任何模式都返回 EPERM，而回退路径用的 `std::fs::copy` 会把源文件的权限位复制到目标（内部调 chmod），于是字节写完后必然在权限复制这一步失败。**修改**：新增 `copy_bytes()`（纯 read/write 循环，不动权限位，目标保持创建时的默认 mode），替换全部回退路径中的 `fs::copy`。

**代价**：复制回退非原子（违背上游的 crash-safe 约定），仅在 rename/link 被文件系统拒绝时才触发；文件 mode 不再与 spool 源一致（同一 umask 下通常无差别）。`user: "0:0"` 或 named volume 仍是更稳的方案。

## Docker Compose 示例

本 fork 的典型用法（本地磁盘存储 + 国内镜像上游）：

```yaml
# compose.yaml
services:
  pypiron:
    image: ghcr.io/my200020002/pypiron:latest
    restart: unless-stopped
    ports:
      - "8180:8080"
    environment:
      PYPIRON_ADMIN_PASS: change-this-password
      PYPIRON_PROXY_UPSTREAM: https://mirrors.tuna.tsinghua.edu.cn/pypi/web/simple
    volumes:
      - ./pypiron-data:/data
```

```bash
docker compose up -d
curl http://localhost:8180/health

# 客户端安装走代理
pip install -i http://localhost:8180/simple six

# 发布（twine）
twine upload --repository-url http://localhost:8180/legacy/ dist/*
```

说明：

- `/data` 是数据目录（索引 + 缓存 wheel）；spool 默认在容器内 `/tmp`，无需挂载。
- 上游可直接用国内镜像（bfsu / TUNA / 阿里，均以 `/simple` 结尾），见修复 1。
- Windows bind mount（virtiofs）下非 root 用户可直接运行，见修复 2；更稳的替代是 named volume。
- 个人内网可加 `PYPIRON_EXCLUDE_NEWER: ""` 关掉"新公开包默认冷却 7 天"。所有 `--flag` 都有对应 `PYPIRON_*` 环境变量，清单见 `docs/reference/configuration.md`。

## 内网 Offline 部署

原则：**离线服务器不配任何上游**（去掉 `PYPIRON_PROXY_UPSTREAM`），所有包必须先进入它的存储，由一台能上外网的机器用 `pypiron sync` 灌入。完整指南见 `docs/guides/air-gapped.md`。

离线服务器 compose（与上文相同，仅去掉上游变量；`PYPIRON_ADMIN_PASS` 供 sync 直连推送，不设则只读）：

```yaml
services:
  pypiron:
    image: ghcr.io/my200020002/pypiron:latest
    restart: unless-stopped
    ports:
      - "8180:8080"
    environment:
      PYPIRON_ADMIN_PASS: change-this-password
    volumes:
      - ./pypiron-data:/data
```

**路线 A：私网专线直推**。外网机准备 `packages.txt`（审批清单，可带版本范围）：

```toml
# pypiron.toml（外网机）
[mirror]
include-packages-from = "packages.txt"
include-dependencies = true      # 连依赖一起带；锁定精确版本则不开，用 uv export 导出清单
exclude-newer = "7 days"

[sync]
from = "https://mirrors.tuna.tsinghua.edu.cn/pypi/web/simple"
to = "http://内网机IP:8180"
admin-user = "admin"
```

```bash
export PYPIRON_SYNC_ADMIN_PASS='change-this-password'
pypiron sync --config pypiron.toml --dry-run   # 预览
pypiron sync --config pypiron.toml             # 中断重跑安全，已传文件会跳过
```

**路线 B：无任何网络连通，介质摆渡**。外网机先起暂存服务器灌包，再打包校验：

```bash
STAGING="$PWD/pypiron-staging" && mkdir "$STAGING"
PYPIRON_DATA_DIR="$STAGING" PYPIRON_ADMIN_PASS=tmp-pass \
  pypiron serve --bind-addr 127.0.0.1:8081
# 另一终端 sync --to http://localhost:8081，完成后 Ctrl+C
pypiron rebuild-index --data-dir "$STAGING"
pypiron verify-index --data-dir "$STAGING" --deep
tar -C "$STAGING" -cf mirror.tar . && sha256sum mirror.tar > mirror.tar.sha256
```

内网机停容器后，**解压到新目录、校验通过再整体替换**（不要覆盖在用目录，否则已删/已 yank 的文件会残留）：

```bash
sha256sum -c mirror.tar.sha256
mkdir /var/lib/pypiron.new && tar -C /var/lib/pypiron.new -xf mirror.tar
pypiron verify-index --data-dir /var/lib/pypiron.new --deep
# 确认后换上新目录，重启容器；旧目录留到客户端确认安装成功为止
```

要点：

- `--concurrency`（默认 16）按链路/磁盘调速；spool 目录需容纳"并发数 × 最大文件"（3 GB 级 GPU wheel 时默认约 50 GB）。
- `exclude-python-below` / 平台过滤可大幅缩小依赖集，见 `docs/reference/configuration.md` 的 Mirror selection。
- sync 会把 OSV advisory feed 一并送入离线机；`PYPIRON_MALWARE_BLOCK=true` 可要求 feed 到位才启动。
- 日常更新：定期重跑同一条 sync 命令（新增审批版本、同步上游 yank、刷新 feed）。


