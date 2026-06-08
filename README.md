# Multica - 飞牛NAS (FNOS) 应用包

AI 驱动的多 Agent 协作平台，支持 Claude Code、Codex、OpenCode 等 AI Agent。

## 快速安装

1. 从 [Releases](releases) 下载最新的 `.fpk` 文件
2. 飞牛 Web 管理界面 → 应用中心 → 手动安装 → 上传 `.fpk`
3. 或命令行安装：`appcenter-cli install-fpk multica_0.3.17_x86_64.fpk -e install.env`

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

## 功能

- 安装向导：端口配置、环境模式（开发/生产）
- 自动生成 JWT_SECRET 和数据库密码
- 升级时保留配置和数据
- 卸载时可选择保留数据

## 登录

安装后浏览器打开 `http://NAS_IP:3000`，开发模式下验证码默认 `888888`。
