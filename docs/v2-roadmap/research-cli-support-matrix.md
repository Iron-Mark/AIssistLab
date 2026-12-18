# Research CLI Support Matrix

This matrix records public source claims and researched command shapes. It is a planning input, not a live report of executable presence, authentication, or adapter readiness. Repository implementation status is maintained in the [adapter backlog](./adapter-backlog.md); PATH presence must be checked at runtime.

No raw executable paths, account names, profile names, or local config paths should be stored in roadmap docs.

## Support Matrix

| Runtime | Adapter kind | Primary command candidates | Detection method | Headless or automation mode | Auth model | Output format | Risk level | Source |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Code | `agent_cli` | `claude` | Explicit path, native install path, PATH | `claude -p` / `claude --print` | Subscription auth or API key; API-key env takes precedence | `text`, `json`, `stream-json` | Medium | [Programmatic usage](https://code.claude.com/docs/en/headless), [API key precedence](https://support.claude.com/en/articles/12304248-manage-api-key-environment-variables-in-claude-code) |
| Gemini CLI | `agent_cli` | `gemini` | Explicit path, package-manager install, PATH | `gemini --prompt` or `gemini -p` | Google account or API configuration, validate per install | `text`, `json` | Medium | [Headless mode](https://google-gemini.github.io/gemini-cli/docs/cli/headless.html), [install/run](https://geminicli.com/docs/get-started/installation/) |
| Codex CLI | `agent_cli` | `codex` | Explicit path, PATH | `codex exec --sandbox read-only` | OpenAI account/API configuration; validate current CLI behavior | Text/stdout | Medium | [Codex exec reference](https://developers.openai.com/codex/cli/reference#codex-exec) |
| Kiro CLI | `agent_cli` | `kiro-cli`, `kiro` | Explicit path, PATH, command-name alias validation | Docs show `kiro-cli chat --no-interactive`; local probe found `kiro` | `KIRO_API_KEY` for headless mode | Text/stdout, validate for structured output | High | [Headless mode](https://kiro.dev/docs/cli/headless/), [CLI commands](https://kiro.dev/docs/cli/reference/cli-commands/) |
| GitHub Copilot CLI | `agent_cli` | `copilot`, possible `gh copilot` integration | Explicit path, PATH, GitHub CLI fallback check | Programmatic/agent usage exists, exact invocation needs adapter validation | `COPILOT_GITHUB_TOKEN`, `GH_TOKEN`, `GITHUB_TOKEN`, keychain, then `gh auth token` fallback | Validate current programmatic output | High | [Command reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference), [auth docs](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/authenticate-copilot-cli) |
| Qwen Code | `agent_cli` | `qwen` | Explicit path, npm/global install, PATH | `qwen -p` / `qwen --prompt` | Qwen/provider-specific CLI auth, validate locally | `text`, `json`, `stream-json` | Medium | [Headless mode](https://qwenlm.github.io/qwen-code-docs/en/users/features/headless/), [GitHub repo](https://github.com/QwenLM/qwen-code) |
| OpenCode | `agent_cli` | `opencode` | Explicit path, PATH | `opencode run [message..]` | Provider configured in OpenCode | Default formatted output or `json` raw events | Medium | [CLI docs](https://open-code.ai/en/docs/cli) |
| Aider | `agent_cli` | `aider` | Explicit path, Python entrypoint, PATH | `aider --message` / `--message-file` | API keys or provider config in Aider | Streaming stdout; no single universal JSON claim here | High | [Scripting docs](https://aider.chat/docs/scripting.html) |
| Ollama | `local_model_server` | `ollama` and local HTTP API | Explicit path, PATH, local server health | `ollama run`, or HTTP API at localhost when server runs | Local models; optional cloud sign-in for some flows | CLI text, HTTP JSON and streaming | Low for local API, Medium for CLI | [CLI docs](https://docs.ollama.com/cli), [API docs](https://docs.ollama.com/api/introduction), [Windows docs](https://docs.ollama.com/windows) |
| LM Studio | `local_model_server` | `lms` and local HTTP API | Explicit path, bundled CLI, PATH, local server health | `lms server start`, SDK or local API | Local models; optional LM Studio login for hub/publish flows | HTTP/SDK responses, OpenAI-compatible and Anthropic-compatible endpoints | Low for local API, Medium for CLI | [CLI docs](https://lmstudio.ai/docs/cli), [developer docs](https://lmstudio.ai/docs/developer) |
| Continue CLI | `agent_cli` | `cn` | Explicit path, npm/global install, PATH | `cn -p` with `--readonly --format json` | Continue account/API key or local provider config | JSON | Medium | [CLI guide](https://docs.continue.dev/guides/cli), [quickstart](https://docs.continue.dev/cli/quickstart) |
| Cursor Agent | `agent_cli` | `cursor-agent` | Explicit path, official install path validation, PATH | `cursor-agent --print --mode ask --output-format json` | Cursor account/subscription | JSON/NDJSON, bounded parser in adapter | High | [Cursor CLI overview](https://cursor.com/docs/cli/overview), [Cursor CLI product page](https://cursor.com/cli) |
| Grok Build CLI | `agent_cli` | `grok` | Local command found; supported discovery paths not validated | `-p`/`--single`; help lists `plain`, `json`, `streaming-json`, `streaming-messages-json`, `stream-json`; no verified no-write guarantee | Not validated for an adapter | Parser contract not validated | High | Current local `grok --help`; read-only mode requires official confirmation |
| agy CLI | `agent_cli` | `agy` | Local command found; supported discovery paths not validated | `--print`/`--prompt`; help lists `text`, `json`, `stream-json`; `--mode plan` is not verified as no-write | Not validated for an adapter | Parser contract not validated | High | Current local `agy --help`; read-only mode requires official confirmation |
| OpenRouter | `api_gateway` | HTTP API / SDK | Env presence and HTTP health | OpenAI-compatible HTTP call | API key | JSON/streaming via HTTP | Medium | [Quickstart](https://openrouter.ai/docs/quickstart) |
| LiteLLM | `api_gateway` | `litellm` proxy or SDK | Explicit proxy URL, health check, PATH optional | OpenAI-compatible proxy | Provider keys or virtual keys | JSON/streaming via HTTP | Medium | [GitHub repo](https://github.com/BerriAI/litellm) |

## Implementation Notes

- Prefer HTTP adapters for Ollama, LM Studio, LiteLLM, and OpenRouter where stable local or gateway APIs exist.
- CLI adapters are implemented for Claude, Gemini, Codex, Kiro, Copilot, Qwen, OpenCode, Aider, Continue, Cursor Agent, Goose, and Cline; see the adapter backlog for implementation notes.
- Validate each CLI with `--help` or an official status command before using a hard-coded invocation.
- Never treat PATH presence as auth readiness.
- Never run agentic CLIs with broad write/tool permissions during smoke tests.
- Grok Build and agy have non-interactive prompt and structured-output flags, but help output does not establish a no-write contract; keep both unimplemented until that contract is independently verified.
- For Kiro, support both documented `kiro-cli` and observed `kiro` command names, but require a runtime command-shape check.
- For Cursor Agent, the adapter uses `--mode ask` and bounded JSON/NDJSON parsing; keep the no-write argument guard and runtime checks aligned with current CLI behavior.
