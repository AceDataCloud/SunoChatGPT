# Seedream Tasks by Ace Data Cloud

Look up one existing Seedream task owned by the connected Ace Data Cloud account. The component shows the state and approved result metadata, such as image dimensions. It refreshes the same task ID. The app exposes the single OAuth-protected `seedream_get_existing_task` tool and sends no media URLs to the widget.

## Local verification

Run `npm run build` and `npm test` from the repository root. The host fixture uses synthetic OAuth identities and a loopback MCP server.

This is an author candidate. Setting `APP_PROFILE=seedream` requires the reviewed issuer and owner-scoped reader in [runtime.json](runtime.json), with the exact `seedream.tasks:read` grant and its own `/mcp` audience. The example origins are reserved fixtures. See the [submission and review checklist](../../production-readiness.md).

[简体中文](README_zh_Hans.md)
