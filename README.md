# AtlasX 二开版 · 官方发行版

> 本仓库为**公开发行仓**，只存放发行物与部署文档。源码在**私有仓库** `liu1272/AtlasX`（不公开）。

企业暴露面收集与变更监控平台 —— 二开增强版（在开源 AtlasX 0.4.2 之上，融合 substrike / icp 查询 / dirsearch 的主动收集手法）。输入域名 / IP / 网段 / 公司名，把暴露面挖出来、去噪、佐证、排序，并持续盯变化。

**当前版本：1.0.0**

## 下载

| 文件 | 说明 |
|---|---|
| `atlasx-1.0.0.tar.gz` | 完整源码部署包（含 Dockerfile + 源码 + 字典指纹，支持原生 / Docker 两种部署） |
| `atlasx-1.0.0-docker.tar.gz` | 预构建 Docker 镜像（`docker load` 后即可用，省去本地构建） |

## 两种部署方式

### 方式一：Docker（推荐）

```bash
# A. 用预构建镜像
docker load -i atlasx-1.0.0-docker.tar.gz    # 镜像 tag：ghcr.io/liu1272/atlasx:1.0.0
cp .env.example .env                          # 填 RADAR_MASTER_KEY / RADAR_MACHINE_ID / 管理员口令
docker compose up -d

# B. 或从源码包构建
tar -xzf atlasx-1.0.0.tar.gz && cd atlasx-1.0.0
cp .env.example .env
docker compose up -d --build
```

打开 `http://<主机>:8000/`，首次登录 `adminx`（强制改密）。

### 方式二：原生（脚本启动，不依赖 Docker）

依赖 Python ≥ 3.11、PostgreSQL 16、`uv`。

```bash
tar -xzf atlasx-1.0.0.tar.gz && cd atlasx-1.0.0
bash bin/install.sh                           # uv sync + 生成 .env
vim .env                                      # 填 MASTER_KEY / DATABASE_URL / MACHINE_ID
.venv/bin/python scripts/docker_db_init.py    # 初始化数据库
bash scripts/daemon.sh start                  # 启动 web + worker
```

## 文档

- 部署：[`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md)
- 安全：[`SECURITY.md`](SECURITY.md)

## 安全声明

本工具仅用于**已获合法授权**的资产梳理与安全研究；「现象」≠ 已验证漏洞，对外提交前须自行复核。切勿直接裸奔公网。
