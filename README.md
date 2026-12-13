# AtlasX 二开版 · 官方发行版

> 本仓库为**公开发行仓**，只存放发行物与部署文档。**源码在私有仓库 `liu1272/AtlasX`（不公开）**。

企业暴露面收集与变更监控平台 —— 二开增强版（在开源 AtlasX 0.4.2 之上，融合 substrike / icp 查询 / dirsearch 的主动收集手法）。输入域名 / IP / 网段 / 公司名，把暴露面挖出来、去噪、佐证、排序，并持续盯变化。

**当前版本：1.0.1**

## 下载

| 文件 | 说明 |
|---|---|
| `atlasx-1.0.1-docker.tar.gz` | 预构建 Docker 镜像（`docker load -i` 后即可用，无需本地构建） |

> 原生（非 Docker）部署需源码，请用**私有仓库** `liu1272/AtlasX` 自行部署。

## Docker 部署

依赖：Docker + Docker Compose v2。

```bash
# 1. 加载镜像（tag：ghcr.io/liu1272/atlasx:1.0.1）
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

## 文档

- 部署：[`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md)
- 安全：[`SECURITY.md`](SECURITY.md)

## 安全声明

本工具仅用于**已获合法授权**的资产梳理与安全研究；「现象」≠ 已验证漏洞，对外提交前须自行复核。切勿直接裸奔公网。
