# Independent service App candidates from one source

Each configuration runs one service independently. `APP_PROFILE` selects exactly one; there is no "all" profile. Each has distinct tool, OAuth scope, UI resource, service binding, bilingual guide and internal listing/runtime draft. Reuse this source instead of copying it into separate repositories. The repository retains the historical SunoChatGPT name; directory naming and future repo split are release decisions, not technical blockers.

| Profile | Brand | Result component |
|---|---|---|
| [acemusic](acemusic/README.md) | ACE Music | original task state, completed track metadata and partial results |
| [suno](suno/README.md) | Suno | music title/duration |
| [seedance](seedance/README.md) | Seedance | video duration/dimensions |
| [happyhorse](happyhorse/README.md) | HappyHorse | video duration/dimensions, per-item failure |
| [gpt-image](gpt-image/README.md) | GPT Image | image dimensions; original gpt-image family + finished_at |
| [nano-banana](nano-banana/README.md) | Nano Banana | image dimensions; original nano-banana family |
| [veo](veo/README.md) | Veo | video duration and frame dimensions |
| [seedream](seedream/README.md) | Seedream | image dimensions |
| [wan](wan/README.md) | Wan | video dimensions |

No process exposes another profile's tool or accepts service/model overrides. Every scope is still proposed; none is permission to create scopes in production. Every trusted readback must validate original service/model, owner/tenant and revocation before returning the envelope. Asset URLs, previews and prompts are not returned.

## Review requirements

The current submission flow uses a plugin ZIP, a verified publisher identity and one connected remote MCP server per plugin. These local profiles expose a read-only tool bounded to the connected Ace Data Cloud account. Their annotations describe that boundary with `readOnlyHint: true`, `destructiveHint: false` and `openWorldHint: false`. Product naming, independent utility and authority to use a logo still require review for the actual listing. [Plugin guidelines](https://developers.openai.com/plugins/plugin-guidelines) · [Submission](https://developers.openai.com/plugins/deploy/submission)

Technical sources: OpenAI openai-apps-sdk-examples@18cc38e78a968712c357bacdc3c79fead5bfc6b4 (mcp_app_basics_node and authenticated_server_python). Service readback source facts pinned in service-contract-sources.json. We do not modify shared MCPs/PlatformBackend/Gateway auth.
