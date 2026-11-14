# 前言

本项目基于 [SundayRX](https://blog.csdn.net/qq_33212020?type=blog) 的 [E5 Renew X](https://blog.csdn.net/qq_33212020/article/details/119747634) 构建（v2.0 已升级至 .NET 11，支持 SQLite 统一持久化、Web 后台系统设置与 TOTP 双重验证）。

详细使用文档请查看 [WiKi](https://github.com/Gladtbam/ms365_e5_renewx/wiki)。

## 链接

- [Microsoft 365 E5 Renew X Docker 部署](https://512300.xyz/posts/22256/)
- [Microsoft 365 E5 Renew X 部署记录](https://512300.xyz/posts/37680/)
- [SundayRX 博客](https://blog.csdn.net/qq_33212020/article/details/119747634)
- [Docker Hub](https://hub.docker.com/r/gladtbam/ms365_e5_renewx)

## 支持版本

| CPU 架构 | 是否支持 |
| :------: | :------: |
| Linux/amd64 v3 | 是 |
| Linux/amd64 v2 | 是 |
| Linux/amd64 | 是 |
| Linux/arm64 | 是 |
| Linux/arm v7 | 是 |

## 部署

拉取镜像：

```bash
docker pull gladtbam/ms365_e5_renewx:latest
# 或
docker pull ghcr.io/gladtbam/ms365_e5_renewx:latest
```

### 快速启动（默认配置）

```bash
docker run -d \
    -p 1066:1066 \
    -e TZ=Asia/Shanghai \
    -v $PWD/appdata:/renewx/appdata \
    --name RenewX \
    --restart unless-stopped \
    gladtbam/ms365_e5_renewx:latest
```

> 注：
> - 默认管理员登录密码为 `12345678`，登录后请及时前往 **管理员功能 → 系统设置** 修改密码及各项配置（无需再手动维护 `Config.xml`）。
> - `/renewx/appdata` 目录用于持久化 SQLite 数据库（`RenewX.db`）与登录 Cookie 加密密钥（`keys/`），请务必挂载持久化目录。
> - 若从旧版升级，保留原 `appdata/`（或将旧版 `Config.xml` 挂载至 `/renewx/Deploy/Config.xml`）首次启动会自动迁移至 SQLite。

### Docker Compose（推荐）

1. 下载 `docker-compose.yaml`：

```bash
wget https://raw.githubusercontent.com/Gladtbam/ms365_e5_renewx/main/docker-compose.yaml
```

2. 创建持久化挂载目录（路径需与 `docker-compose.yaml` 中的 `device` 一致）：

```bash
mkdir -p /opt/renewx/appdata
```

3. 启动容器：

```bash
docker compose up -d
```

## 自行构建

在包含 `Dockerfile` 与 `Microsoft365_E5_Renew_X.zip` 的目录下执行：

```bash
docker build -f Dockerfile -t ms365_e5_renewx . --no-cache
```

## Nginx 反向代理

若由 Nginx 统一提供 HTTPS（推荐），本地容器保持默认 HTTP 监听 `1066` 即可，反代配置需传递转发头以确保 OAuth 回调与 Cookie 正常识别：

```nginx
location / {
    proxy_set_header Host $http_host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $http_host;
    proxy_redirect off;
    proxy_pass http://127.0.0.1:1066;
}
```
