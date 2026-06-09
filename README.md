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

## 功能特性

- 安装向导：端口配置、环境模式（开发/生产）
- 自动生成 JWT_SECRET 和数据库密码（安装/升级自动复用）
- 前端通过 `backend` 网络别名代理到后端（避免 DNS 解析失败）
- compose 项目名 `name: multica`（确保 NAS 重启后自动拉起）
- 升级时保留配置和数据
- 卸载时可选择保留数据

## 登录

安装后浏览器打开 `http://NAS_IP:3000`，开发模式下验证码默认 `888888`。

## 注意事项

- 数据库密码和 JWT 密钥保存在 `/vol1/@appdata/multica/` 下的隐藏文件中
- 卸载时选择「保留数据」可在重新安装后恢复所有数据
- 如需从旧部署迁移数据，需将旧 pgdata 复制到新路径并匹配数据库密码
