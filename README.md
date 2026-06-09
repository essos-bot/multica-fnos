# Multica - 飞牛NAS (FNOS) 应用包

AI 驱动的多 Agent 协作平台，支持 Claude Code、Codex、OpenCode 等 AI Agent。

## 快速安装

1. 从 [Releases](releases) 下载最新的 `.fpk` 文件
2. 飞牛 Web 管理界面 → 应用中心 → 手动安装 → 上传 `.fpk`
3. 或命令行安装：
```bash
appcenter-cli install-fpk multica_0.3.17_x86_64.fpk -e install.env
```

## 安装配置 (install.env)

```env
wizard_frontend_port=3000
wizard_backend_port=8080
wizard_app_env=development
wizard_dev_code=888888
wizard_allow_signup=true
```

## 架构

| 容器 | 镜像 | 端口 |
|------|------|------|
| multica-frontend | ghcr.io/multica-ai/multica-web:v0.3.17 | 3000 |
| multica-backend | ghcr.io/multica-ai/multica-backend:v0.3.17 | 8080 |
| multica-postgres | pgvector/pgvector:pg17 | 5432 (内部) |

前端通过 `backend` 网络别名在 Docker 内部代理到后端，外网只需暴露 3000 端口。

## 功能特性

- 安装向导：端口配置、环境模式（开发/生产）
- 自动生成 JWT_SECRET 和数据库密码（安装/升级自动复用）
- 升级时保留配置和数据
- 卸载时可选择保留数据

## 登录

安装后浏览器打开 `http://NAS_IP:3000`，开发模式下验证码默认 `888888`。

## 外网访问（FN Connect）

开启 FN Connect 后，在应用设置中填写自定义反向代理 URL：

```
https://multica.gain007.fnos.net
```

`ui/config` 中的 `grantPrivilege: all` 和 `advanceGrantPrivilege: true` 让 fnOS 允许外网子域名路由。
`CORS_ALLOWED_ORIGINS` 需同时包含局域网和外网地址，确保两种网络下都能正常登录。

## 注意事项

- 数据库密码和 JWT 密钥保存在 `/vol1/@appdata/multica/` 下的隐藏文件中
- 卸载时选择「保留数据」可在重新安装后恢复所有数据
- 如需从旧部署迁移数据，需将旧 pgdata 复制到新路径并匹配数据库密码

## 踩坑记录

### 1. fnOS 不读取 .env 文件

fnOS 运行 docker compose 时不自动加载 `.env` 文件，导致 `${POSTGRES_PASSWORD}` 等变量为空，postgres 启动失败。

**解决**：`install_callback` 直接生成硬编码值的 `docker-compose.yaml`，不依赖变量替换。

### 2. 前端代理 DNS 解析失败

multica-web 镜像内部硬编码了 `http://backend:8080` 作为 API 地址，但 compose 中服务名是 `multica-backend`，导致前端 500 错误。

**解决**：给 `multica-backend` 添加网络别名 `backend`：
```yaml
networks:
  multica-net:
    aliases:
      - backend
```

### 3. NAS 重启后服务不自启

Docker compose 项目名默认从目录名派生，fnOS 找不到名为 `multica` 的项目。

**解决**：在 `docker-compose.yaml` 顶部显式指定 `name: multica`。

### 4. 模板 compose 中的非法路径

fpk 中的模板 `docker-compose.yaml` 如使用 `placeholder` 等非法卷路径，fnOS 安装时校验 compose 会失败。

**解决**：模板中使用 `${TRIM_PKGVAR}`（fnOS 运行时替换），`install_callback` 会在安装后覆盖为硬编码值。

### 5. 外网子域名访问

fnOS 应用中心「自定义 URL」功能需要应用 `ui/config` 中包含 `grantPrivilege` 和 `advanceGrantPrivilege` 字段，否则 fnOS 不会为该应用创建子域名路由。

**解决**：`ui/config` 添加：
```json
"grantPrivilege": "all",
"advanceGrantPrivilege": true
```
