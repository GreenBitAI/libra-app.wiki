# Libra Serve 客户部署手册

> 读者：客户运维或负责私有化部署的工程师。
> 范围：单机 Docker Compose 部署，包含 Serve API 和同源 UI。
> 目录约定：本文所有命令以部署目录 `~/libra-serve`（普通用户主目录下）为例；
> 若部署在专用账号或 `/opt` 下，把路径整体替换即可，其余命令不变。

## 1. 交付包确认

开始前应从 Vendor 获得以下交付物：

| 交付物 | 说明 |
|---|---|
| Serve 镜像 | 离线 archive 或私有 registry 引用 |
| UI 镜像 | 离线 archive 或私有 registry 引用 |
| `license.lic` | 按本部署实例签发的离线 License |
| `deployment_id` | 部署身份，必须写入 `LIBRA_DEPLOYMENT_ID` |
| 镜像 checksum | 离线交付时用于完整性校验 |
| Release notes / 支持入口 | 包含版本、回滚窗口和支持联系方式 |

镜像必须使用固定版本或 digest，不要使用 `latest`。Default tenant token 由客户在安装
时生成，不需要 Vendor 代管。

## 2. 环境要求

| 项 | 建议 |
|---|---|
| 操作系统 | Linux x86_64；Ubuntu 22.04/24.04 或 RHEL 9 为参考环境 |
| Container runtime | Docker Engine 24+（snap 版 docker 无法访问 `~/` 之外路径，请使用 apt/官方源安装） |
| Compose | Docker Compose v2 |
| 规格 | 最低 2 vCPU / 4 GiB / 20 GiB；实际规格按模型、并发和 Artifact 保留策略评估 |
| 网络 | 可访问 LLM Provider 和企业 Tool/MCP；License 不需要访问外部 License Server；首次模型目录刷新需要可访问 `https://models.dev`（之后快照持久化） |
| 入口 | 建议由 Nginx、Caddy 或企业网关终止 TLS |
| 安全 | 只暴露到内网或受控边界；不要把无 TLS 的服务发布到公网 |

## 3. 安装目录和交付文件

部署目录为 `~/libra-serve`（示例；可用任意普通用户目录）：

```bash
mkdir -p ~/libra-serve/license ~/libra-serve/secrets
cd ~/libra-serve
```

离线镜像 archive 先核对 checksum，再加载：

```bash
sha256sum -c libra-serve-20260907-images.tar.gz.sha256
docker load < libra-serve-20260907-images.tar.gz
```

使用私有 registry 时，先完成 `docker login`。镜像拉取在创建 Compose 配置后执行。

安装 License：

```bash
install -m 0444 license.lic license/license.lic
```

生成本部署实例的 default tenant token（容器用户 10001 读取；`chown` 需要
sudo/root 一次）：

```bash
openssl rand -hex 32 | tee secrets/tenant-token >/dev/null
sudo chown 10001:10001 secrets/tenant-token
sudo chmod 0400 secrets/tenant-token
```

Token 不进入 Git、邮件、IM、工单、日志或容器命令行。

> 权限说明：token 文件属主固定为容器用户 `10001`、`0400`，容器进程可直接读取；
> 运维侧（普通用户）读取需经 `sudo cat`（后续验收/续期命令已按此编写）。

### 认证模式（`LIBRA_AUTH_MODE`）

默认 `auto`：配置了 default tenant token 时受保护端点要求 `Bearer <token>`；
未配置 token 时受保护端点全部拒绝（fail closed，`/v1/status`、`/v1/version` 与
契约文档仍公开）。

受信内网或演示部署可显式开放认证（在 `.env` 设置后重新创建容器）：

```bash
LIBRA_AUTH_MODE=open   # 受保护端点不要求 Bearer
```

`open` 是部署层对「除公开端点外必须认证」的显式退出；监听 `0.0.0.0` 时任何可达
客户端都可调用业务 API，请仅在受信网络使用。未知取值按 `auto` 处理并打印告警。

数据（数据库、Provider 凭据、Artifact 与配置）全部持久化在数据卷中，随备份与恢复；客户无需直接访问内部文件。

## 4. 创建配置

### 4.1 `.env`

```bash
cat > .env <<'EOF'
LIBRA_SERVE_IMAGE=ghcr.io/greenbitai/libra-serve:20260907
LIBRA_UI_IMAGE=ghcr.io/greenbitai/libra-ui:20260907

LIBRA_DEPLOYMENT_ID=REPLACE_WITH_DEPLOYMENT_ID

# 端口绑定：默认仅 loopback（本机 + 前置反向代理）。
# UI 需经受信内网/远程办公网络直连时改为 0.0.0.0:8080（受信边界，勿直连公网）；
# serve API 端口保持 loopback，外部访问统一走 UI 同源代理。
# ⚠️ 0.0.0.0 只用于测试/演示期临时放开；任何可达该端口的客户端都能访问 UI 与
# 其代理的 API，正式上线前必须恢复 loopback 并交由 Nginx/Caddy/企业网关收敛
# （见第 8 章），或依赖网络层 ACL 严格缩围。
LIBRA_SERVE_HTTP_PORT=127.0.0.1:18080
LIBRA_UI_HTTP_PORT=127.0.0.1:8080

# 可选：open = 显式开放认证（受信内网/演示）；缺省 auto
# LIBRA_AUTH_MODE=open
EOF
chmod 600 .env
```

`LIBRA_DEPLOYMENT_ID` 在部署生命周期内不得随意变更；变更会导致 License 判定为
`deployment-mismatch`。

### 4.2 `docker-compose.yml`

完整模板如下：

```yaml
services:
  serve:
    image: ${LIBRA_SERVE_IMAGE}
    user: "10001:10001"
    entrypoint: /usr/local/bin/libra
    command:
      - serve
      - --addr
      - 0.0.0.0:8342
    environment:
      LIBRA_LICENSE_FILE: /run/secrets/license
      LIBRA_DEPLOYMENT_ID: ${LIBRA_DEPLOYMENT_ID}
      LIBRA_TENANT_TOKEN_FILE: /run/secrets/tenant_token
      LIBRA_AUTH_MODE: ${LIBRA_AUTH_MODE:-auto}
    volumes:
      - ./license/license.lic:/run/secrets/license:ro
      - ./secrets/tenant-token:/run/secrets/tenant_token:ro
      - libra-state:/home/libra/.libra
      - libra-workspaces:/workspaces
    ports:
      - "${LIBRA_SERVE_HTTP_PORT}:8342"
    healthcheck:
      test: ["CMD", "sh", "-c", "curl -fsS http://127.0.0.1:8342/v1/status | grep -q '\"ready\":true'"]
      interval: 10s
      timeout: 3s
      retries: 30
      start_period: 5s
    restart: unless-stopped

  ui:
    image: ${LIBRA_UI_IMAGE}
    depends_on:
      serve:
        condition: service_healthy
    volumes:
      - ./secrets/tenant-token:/run/secrets/tenant_token:ro
    ports:
      - "${LIBRA_UI_HTTP_PORT}:8080"
    healthcheck:
      test: ["CMD", "wget", "-q", "-O", "-", "http://127.0.0.1:8080/"]
      interval: 5s
      timeout: 3s
      retries: 12
      start_period: 5s
    restart: unless-stopped

volumes:
  libra-state:
    name: libra-serve-state
    external: true
  libra-workspaces:
    name: libra-serve-workspaces
    external: true
```

> 卷由 4.3 显式预创建并设置属主，模板以 `external: true` 引用（避免 Compose 尝试
> 自建同名卷与初始化流程冲突）；**必须先完成 4.3 再首次 `docker compose up`**。

UI 通过同源 Nginx 代理访问 Serve。`auto` 模式下代理层可注入 tenant token（浏览器
不获得 token）；`open` 模式无需任何 token。`serve` 的 loopback 端口用于 API 验收和
运维诊断；不需要直连 API 时，可通过防火墙继续限制。

### 4.3 初始化数据卷

Serve 以 UID/GID `10001` 运行。首次创建 named volume 后设置属主：

```bash
docker volume create libra-serve-state
docker volume create libra-serve-workspaces

docker run --rm -v libra-serve-state:/data alpine chown 10001:10001 /data
docker run --rm -v libra-serve-workspaces:/data alpine chown 10001:10001 /data
```

只有首次初始化空数据卷时执行；不要对已有数据卷重复执行递归 chown。此步骤必须先于
首次 `docker compose up`（模板卷声明为 `external: true`，未创建会导致启动失败）。

## 5. 启动

```bash
cd ~/libra-serve
docker compose config
docker compose up -d
docker compose ps
docker compose logs -f --tail=100 serve
```

首次启动会自动初始化当前 target SQLite schema。数据库 migration 由 Serve 启动流程执行；
不要手工修改 SQLite。

## 6. 安装验收

### 6.1 状态和 License

以下为默认 `auto` + token 部署的验收；`open` 部署跳过「认证负向」一节。

以下命令使用 `jq` 格式化输出（未安装时可 `apt install jq`，或用
`python3 -m json.tool` 替代管道）：

```bash
curl -fsS http://127.0.0.1:18080/v1/status | jq
curl -fsS http://127.0.0.1:18080/v1/version | jq

TOKEN="$(sudo cat ~/libra-serve/secrets/tenant-token)"

curl -fsS \
  -H "Authorization: Bearer ${TOKEN}" \
  http://127.0.0.1:18080/v1/capabilities | jq

curl -fsS \
  -H "Authorization: Bearer ${TOKEN}" \
  http://127.0.0.1:18080/v1/admin/license/status | jq
```

有效 License 下预期：

- `/v1/status` 返回 HTTP 200，`ready:true`，`lifecycle:running`；
- `/v1/admin/license/status` 返回 `state:"valid"`；
- `/v1/capabilities` 返回 HTTP 200。

认证负向检查（仅 `auto` + token 部署）：

```bash
curl -sS -o /dev/null -w 'missing token: %{http_code}\n' \
  http://127.0.0.1:18080/v1/capabilities

curl -sS -o /dev/null -w 'wrong token: %{http_code}\n' \
  -H 'Authorization: Bearer wrong-token' \
  http://127.0.0.1:18080/v1/capabilities
```

预期两个结果都是 HTTP 401。

### 6.2 UI 与首个对话

打开 `http://127.0.0.1:8080`（本机）；若按 4.1 把 UI 端口改为 `0.0.0.0` 供受信内网/
远程访问，则从对端设备用该主机对应地址访问（如 `http://<host-ip>:8080`）：

1. UI 是远程（Serve）形态，**不要求任何账号登录**；`auto` 部署的访问令牌由同源
   代理注入，`open` 部署无令牌要求。
2. 在 **Settings → Developer → Access Token** 可查看/配置直连 API 的服务令牌
   （一般无需手动配置）。
3. 配置首个 Provider（Settings → Providers，或 Customize → Tools → 图像生成
   配置媒体工具）。Provider key 保存在 `libra-serve-state` 的 SQLite 中，随数据卷
   备份和恢复；不要写入镜像、Compose 命令行或环境文件。
4. 发送消息验证回复。若配置的模型没有响应，执行一次模型目录刷新后重试：

```bash
curl -sS -X POST -H 'Content-Type: application/json' -d '{}' \
  http://127.0.0.1:18080/v1/models/refresh | jq '.outcome.kind'
```

客户专属 Skill 应按交付清单显式导入；不要假设公开镜像中已包含企业 Skill。

### 6.3 Artifact 下载

如果交付范围包含 `image_generation` / Artifact，使用已配置的 Provider 在 UI 中生成一张
图片，然后记录 `session_id` 和 `artifact_id`。

```bash
SID=REPLACE_WITH_SESSION_ID
AID=REPLACE_WITH_ARTIFACT_ID
TOKEN="$(sudo cat ~/libra-serve/secrets/tenant-token)"

curl -fsS \
  -H "Authorization: Bearer ${TOKEN}" \
  "http://127.0.0.1:18080/v1/artifacts?session_id=${SID}" | jq

curl -fsS \
  -H "Authorization: Bearer ${TOKEN}" \
  "http://127.0.0.1:18080/v1/artifacts/${AID}" | jq

curl -fsS -D /tmp/libra-artifact.headers \
  -H "Authorization: Bearer ${TOKEN}" \
  "http://127.0.0.1:18080/v1/artifacts/${AID}/content" \
  -o /tmp/libra-artifact.bin

grep -i '^ETag:' /tmp/libra-artifact.headers
sha256sum /tmp/libra-artifact.bin
```

本地文件 SHA-256 必须等于 Artifact metadata 中的 `sha256`。重启 Serve 后重复下载，
checksum 也必须一致。

## 7. 运行日志与支持

运行日志通过 `docker compose logs serve` 查看；需要协助排查时，提供该输出即可
（含时间、级别、模块与 `session` 上下文，不包含 API key 或消息正文）。License、
模型或会话异常时可先参考第 12 章常见问题表自助处理。

## 8. 企业访问入口

推荐使用反向代理终止 TLS。Caddy 示例：

```text
libra.example.internal {
    reverse_proxy 127.0.0.1:8080
}
```

Nginx 示例：

```nginx
server {
    listen 443 ssl;
    server_name libra.example.internal;

    ssl_certificate     /etc/nginx/certs/libra.example.internal.crt;
    ssl_certificate_key /etc/nginx/certs/libra.example.internal.key;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;

        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
}
```

v1 承诺 REST 与 SSE，不承诺 WebSocket。SSE 需要关闭代理缓冲，并配置足够的读超时。

## 9. License 运维

| 状态 | 表现 | 动作 |
|---|---|---|
| `valid` | 正常服务 | 无 |
| `expired-grace` | 可继续使用，但 UI/API 提示续费 | 联系 Vendor 续期 |
| `view-only` | 只读；不能创建或执行新业务 | 安装续期 License 后恢复 |
| `not-yet-valid` | fail closed，进程 degraded running | 核对服务器时间与 `not_before` |
| `missing` / `invalid` | fail closed，进程 degraded running | 检查文件路径、完整性和交付版本 |
| `deployment-mismatch` | fail closed，进程 degraded running | 核对 `.env` 与 License 的 `deployment_id` |

续期时获取新 `license.lic` 后：

```bash
cd ~/libra-serve
install -m 0444 new-license.lic license/license.lic
docker compose up -d --force-recreate serve

TOKEN="$(sudo cat secrets/tenant-token)"
curl -fsS http://127.0.0.1:18080/v1/status | jq
curl -fsS \
  -H "Authorization: Bearer ${TOKEN}" \
  http://127.0.0.1:18080/v1/admin/license/status | jq
```

续期前确认新 License 的 `deployment_id` 未变化。

## 10. 升级

升级原则：

1. 先备份数据；
2. 只使用 Vendor 发布的匹配 Serve/UI 镜像版本；
3. 不跳过 Vendor release notes 中声明的升级限制；
4. 不使用 `latest`；
5. 升级失败先回滚镜像，不手工修改数据库。

示例：

```bash
cd ~/libra-serve
# 升级前先按第 11 章执行一致性备份（.env/license/token/数据卷）
docker compose down
$EDITOR .env
docker compose up -d
curl -fsS http://127.0.0.1:18080/v1/status | jq
```

离线环境改为加载新 archive 后更新 `.env` 中的镜像引用。

## 11. 备份与恢复

至少备份：

1. `.env`；
2. `license.lic`；
3. default tenant token；
4. `libra-serve-state` 数据卷（含 SQLite、Artifact、定制文件与日志）；
5. 需要审计的容器日志。

生产低峰期先停止写入，再执行一致性备份：

```bash
cd ~/libra-serve
BACKUP_DATE=$(date +%F)
docker compose down
tar -czf "/backup/libra-config-${BACKUP_DATE}.tar.gz" ~/libra-serve

docker run --rm \
  -v libra-serve-state:/state:ro \
  -v /backup:/backup \
  alpine tar -czf "/backup/libra-state-${BACKUP_DATE}.tar.gz" -C /state .

sha256sum /backup/libra-*-${BACKUP_DATE}.tar.gz \
  > "/backup/libra-${BACKUP_DATE}.sha256"
```

恢复前必须停止 Serve、核对 checksum 并获得变更审批：

```bash
cd ~/libra-serve
docker compose down
docker volume rm libra-serve-state
docker volume create libra-serve-state

docker run --rm \
  -v libra-serve-state:/state \
  -v /backup:/backup:ro \
  alpine sh -c 'tar -xzf /backup/libra-state-REPLACE_WITH_DATE.tar.gz -C /state'

docker run --rm -v libra-serve-state:/data alpine chown 10001:10001 /data
docker compose up -d
```

恢复演练必须验证 Serve 启动、License 有效、Session 可读和 Artifact 可下载。

## 12. 常见问题

| 现象 | 排查 |
|---|---|
| `/v1/status` 返回 `ready:false` | 查看 `docker compose logs serve` 和 `/v1/admin/license/status` |
| `missing` | 确认 `license/license.lic` 存在且非空 |
| `invalid` | 确认文件来自 Vendor、未被编辑，且镜像版本匹配 |
| `deployment-mismatch` | 比较 `.env` 和 Vendor 交付的 `deployment_id` |
| HTTP 401 | 检查 `Authorization: Bearer` token；不要把 License 当 token；`open` 模式无 401 |
| UI 发消息一直转圈/无响应 | 执行模型目录刷新后重试（见 6.2）；仍无效则联系 Vendor 支持并提供 `docker compose logs serve` 输出 |
| 模型没有响应 | `POST /v1/models/refresh` 后重试；仍无效核对模型名与 Provider 配置 |
| 定制工具保存后不生效 | Customize → Tools 保存后**重启 serve** 生效 |
| UI 不可用 | 确认 `serve` healthy、UI 容器 running、8080 端口绑定正确 |
| SSE 断开 | 检查反向代理 buffering 和 idle timeout |
| Artifact 缺失或 410 | 确认 state volume 未删除，检查磁盘和 retention policy |
| 磁盘增长 | 检查日志采集、Artifact retention 和 Provider request snapshot 保留 |

## 13. 卸载

只停止应用：

```bash
cd ~/libra-serve
docker compose down
```

只有确认不再需要数据且备份完成时，才删除数据卷：

```bash
docker volume rm libra-serve-state libra-serve-workspaces
```
