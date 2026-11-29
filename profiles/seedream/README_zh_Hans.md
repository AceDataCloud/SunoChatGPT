# Seedream Tasks by Ace Data Cloud

查询当前 Ace Data Cloud 账户已有的 Seedream 任务。组件显示任务状态和允许的结果元数据，并用同一个 ID 刷新。`seedream_get_existing_task` 只接受任务 ID，使用独立的 `seedream.tasks:read` OAuth 权限。媒体链接和原始服务响应不会进入组件。

本地执行 `npm run build` 和 `npm test`，用合成身份验证 MCP 工具和组件资源。实际部署仍需授权服务器和只读任务接口。[送审条件](../../production-readiness.md) · [English](README.md)
