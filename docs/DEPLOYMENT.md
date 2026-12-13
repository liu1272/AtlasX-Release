# 部署文档

## 一、Docker 部署

依赖：Docker + Docker Compose v2。

```bash
# 1. 加载预构建镜像（tag：ghcr.io/liu1272/atlasx:1.0.1）
docker load -i atlasx-1.0.1-docker.tar.gz

# 2. 配置
cp .env.example .env
# 编辑 .env，至少填：
#   RADAR_MASTER_KEY   —— python3 -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
#   RADAR_MACHINE_ID   —— 任意随机串（web/worker 必须一致）
#   RADAR_DEFAULT_ADMIN_PASSWORD —— 首次管理员口令

# 3. 启动
docker compose up -d
```

打开 `http://<主机>:8000/`，首次登录 `adminx`（强制改密）。

- 容器：`db`（postgres:16）+ `web` + `worker`。
- 数据卷：`atlasx_pgdata`（库）/ `atlasx_var`（用户字典指纹）/ `atlasx_engine` / `atlasx_updates`。
- 停止：`docker compose down`（保留数据）；清库：`docker compose down -v`。
- worker 跑 ksubdomain 原生爆破需 `NET_RAW`（compose 已 `cap_add`），无能力时自动 DNS 回退。

## 二、原生部署（非 Docker）

原生部署需**源码**，用私有仓库：

```bash
git clone https://github.com/liu1272/AtlasX.git && cd AtlasX
bash bin/install.sh                           # uv sync + 生成 .env
vim .env                                      # 填 MASTER_KEY / DATABASE_URL / MACHINE_ID
.venv/bin/python scripts/docker_db_init.py    # 初始化数据库
bash scripts/daemon.sh start                  # 启动 web + worker（默认 127.0.0.1:8001）
```

## 三、关键配置（.env）

| 变量 | 必填 | 说明 |
|---|---|---|
| `RADAR_MASTER_KEY` | ✅ | Fernet 主密钥（`Fernet.generate_key()`） |
| `RADAR_DATABASE_URL` | ✅ | `postgresql+psycopg://user:pass@host:5432/db` |
| `RADAR_MACHINE_ID` | ✅ | 本机绑定码；docker web/worker 必须同值 |
| `RADAR_DEFAULT_ADMIN_USER/PASSWORD` | 建议 | 首次管理员账号/口令（默认 adminx） |
| `RADAR_ACCESS_TOKEN` | 可选 | 机器入口 `Authorization: Bearer <token>` |
| `RADAR_PROXY_POOL` | 可选 | 静态代理列表，空=直连 |
| `RADAR_PROXY_AUTO_FETCH` | 可选 | `=1` 池空自动抓代理验活（免费源不稳，建议填 PROXY_POOL） |
| `RADAR_VERIFY_SSL` | 可选 | TLS 校验；企业中间人环境设 `0` |
| `RADAR_DIRBRUTE_WORDS` | 可选 | 目录爆破单资产路径上限（默认 2000） |
| `RADAR_DIRBRUTE_MISS_FAIL` | 可选 | 连续 N 条 404 判空站跳过（默认 50） |
| `RADAR_RISKBIRD_DEPTH` | 可选 | 公司名展开子公司递归层数（默认 2） |
| `ATLASX_HTTP_PORT` | 可选 | Docker web 对外端口（默认 8000） |

## 四、对外接入

- **查询 API（只读 REST）**：导航「接入」页生成 token，请求头 `Authorization: Bearer <token>` / `X-API-Key: <token>`，端点 `/api/v1/*`。
- **MCP（读写，供 AI 平台）**：「接入」页开启 + 生成 token，Streamable HTTP 连 `http://<主机>:8000/mcp/`，15 工具（建企业/建项目/发起扫描 + 资产查询）。

## 五、异常速查

| 现象 | 处理 |
|---|---|
| 某采集源报错 / 无 key | 该源自动跳过，不影响其他源 |
| 扫描 partial | 部分源失败，断点续扫 |
| 证书校验失败 | 已自动降级 `verify=False`；仍失败设 `RADAR_VERIFY_SSL=0` |
| 子域爆破没结果 | 缺字典 / 无 raw socket 自动 DNS 回退 / 泛解析折叠 |
| 目录爆破慢 | 正常（2000 条 × 目标响应速度）；调 `RADAR_DIRBRUTE_WORDS` |
| OneForAll 报 missing venv | 容器未打包其 .venv，该源降级跳过（子域爆破已由 ksubdomain 覆盖） |
| 登录被 303 踢到改密页 | 首次登录强制改密，先改密码 |
