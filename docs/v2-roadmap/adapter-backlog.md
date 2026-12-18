# Adapter Backlog

Adapter status below reflects implementation in the repository, not whether a CLI happens to be installed on a particular workstation. Add new adapters progressively, proving one reusable pattern before adding more providers of that kind.

## Tier 1: First Multi-Provider CLI Adapters

### Claude Code

- Command: `claude`
- Smoke test: `claude -p "Reply exactly: OK"` with safe flags already proven in v1.
- Auth: local Claude subscription profile or API key.
- Current status: reference implementation.
- Main risk: API-key env precedence can bypass subscription auth.
- Implementation note: keep the existing Claude privacy model and profile hashing.

### Gemini CLI

- Command: `gemini`
- Smoke test candidate: `gemini -p "Reply exactly: OK" --output-format json`
- Auth: validate current Google/Gemini CLI auth mode before implementation.
- Current status: implemented as `gemini_cli` in the shared Tier 1 adapter factory; local executable and authentication availability vary by environment.
- Main risk: tool permissions and sandbox behavior may differ by install mode.
- Source: [Gemini headless mode](https://google-gemini.github.io/gemini-cli/docs/cli/headless.html)

### Codex CLI

- Command: `codex`
- Smoke test candidate: `codex exec "Reply exactly: OK"`
- Auth: validate current Codex CLI login/API behavior before implementation.
- Current status: implemented as `codex_cli` in the shared Tier 1 adapter factory; its smoke invocation uses Codex's read-only sandbox. Local executable and authentication availability vary by environment.
- Main risk: agentic execution and sandbox behavior need strict no-write smoke settings.
- Source: [Codex exec reference](https://developers.openai.com/codex/cli/reference#codex-exec)

### Kiro CLI

- Command candidates: `kiro-cli`, `kiro`
- Smoke test candidate: `kiro-cli chat --no-interactive "Reply exactly: OK"`
- Auth: `KIRO_API_KEY` for documented headless mode.
- Current status: implemented as `kiro_cli`; discovery checks both `kiro-cli` and `kiro`, and warns when only the latter is found. Local executable and authentication availability vary by environment.
- Main risk: documented command name differs from an observed command alias; verify the detected CLI's headless behavior before activation.
- Source: [Kiro headless mode](https://kiro.dev/docs/cli/headless/)

### GitHub Copilot CLI

- Command candidates: `copilot`, `gh copilot`
- Smoke test: `copilot -p "Reply exactly: OK"`; the adapter also checks the `gh` command candidate.
- Auth: `COPILOT_GITHUB_TOKEN`, `GH_TOKEN`, `GITHUB_TOKEN`, keychain, or GitHub CLI token fallback.
- Current status: implemented as `copilot_cli` in the shared Tier 1 adapter factory; local executable and authentication availability vary by environment.
- Main risk: Copilot CLI may be more task/agent oriented than a simple text generator; validate current CLI behavior before activation.
- Source: [Copilot CLI reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference), [auth docs](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/authenticate-copilot-cli)

### Qwen Code

- Command: `qwen`
- Smoke test candidate: `qwen -p "Reply exactly: OK" --output-format json`
- Auth: validate local Qwen/provider auth mode before implementation.
- Current status: implemented as `qwen_cli` in the shared Tier 1 adapter factory; local executable and authentication availability vary by environment.
- Main risk: auto-approval flags must not be used in smoke tests.
- Source: [Qwen headless mode](https://qwenlm.github.io/qwen-code-docs/en/users/features/headless/)

## Tier 2: Optional Local And Open-Source Adapters

### OpenCode

- Command: `opencode`
- Smoke test: `opencode run --format json "Reply exactly: OK"`
- Auth: provider configuration inside OpenCode.
- Current status: implemented (`opencode_cli`) with bounded NDJSON event parser and localhost-only production gate (`production_rejected`). Local executable availability is environment-dependent.
- Main risk: output is raw event JSON only with `--format json`; adapter needs parser.
- Source: [OpenCode CLI docs](https://open-code.ai/en/docs/cli)

### Aider

- Command: `aider`
- Smoke test: `aider --message "Reply exactly: OK" --no-auto-commits --dry-run --no-git`
- Auth: provider keys or Aider config.
- Current status: implemented (`aider_cli`) with no-write dry-run guard, `permission_required` prompt mapping, and localhost-only production gate (`production_rejected`). Local executable availability is environment-dependent.
- Main risk: Aider is optimized for file editing, so no-write smoke tests need careful flags.
- Source: [Aider scripting docs](https://aider.chat/docs/scripting.html)

### Ollama

- Command/API: `ollama`, local HTTP API.
- Smoke test candidate: HTTP generate call to configured local model.
- Auth: local model availability, optional sign-in for some flows.
- Current status: implemented as the `ollama` local-model-server adapter. It uses the local HTTP API; server and model availability are environment-dependent.
- Main risk: no model may be installed or loaded.
- Source: [Ollama CLI docs](https://docs.ollama.com/cli), [Ollama API docs](https://docs.ollama.com/api/introduction)

### LM Studio

- Command/API: `lms`, local HTTP API.
- Smoke test candidate: local API call after server status check.
- Auth: local model/server readiness; optional login for hub/publish flows.
- Current status: implemented as the `lm_studio` local-model-server adapter. It uses the local HTTP API; server and model availability are environment-dependent.
- Main risk: the GUI may need to run once before CLI works; local server may not be started.
- Source: [LM Studio CLI docs](https://lmstudio.ai/docs/cli), [developer docs](https://lmstudio.ai/docs/developer)

## Tier 3: Research And Gateway Adapters

### Cursor Agent

- Command: `cursor-agent`
- Smoke test: `cursor-agent --print --mode ask --output-format json "Reply exactly: OK"` (guarded by `assertSafeCursorAgentArgs` forbidding `-f`/`--force`/`--yolo`/`--approve-mcps`/`--trust`/`--auto-review`)
- Auth: `cursor-agent login` subscription auth or local `CURSOR_API_KEY` (`GROK_BUILD_API_KEY` stripped in sanitized env)
- Current status: implemented (`cursor_agent_cli`) with Windows `%LOCALAPPDATA%\cursor-agent` + POSIX `~/.local/bin/cursor-agent` discovery, bounded JSON/NDJSON parser, and localhost-only production gate (`production_rejected`); installed on this development machine (`2026.12.02-8b70b6c`).
- Main risk: headless `--print` mode enables tools by default unless explicitly pinned to `--mode ask` / `--mode plan`.
- Source: [Cursor CLI overview](https://cursor.com/docs/cli/overview), [Cursor CLI product page](https://cursor.com/cli)

### Continue CLI

- Command: `cn`
- Smoke test: `cn -p "Reply exactly: OK" --readonly --format json` (guarded by `assertSafeContinueArgs` forbidding `--auto` and `--allow`)
- Auth: `cn login` or `CONTINUE_API_KEY`
- Current status: implemented (`continue_cli`) with read-only headless JSON guard and localhost-only production gate (`production_rejected`). Local executable availability is environment-dependent.
- Main risk: headless mode requires `--readonly` to block write tools cleanly.
- Source: [Continue CLI guide](https://docs.continue.dev/guides/cli), [Continue CLI quickstart](https://docs.continue.dev/cli/quickstart)

### Goose

- Command: `goose`
- Smoke test: `goose run --no-session --output-format json --text "Reply exactly: OK"` with `GOOSE_MODE=chat` forced in child env (guarded by `assertSafeGooseArgs` forbidding `--with-extension`, `--with-builtin`, `--with-remote-extension`, and `--auto`)
- Auth: `goose configure`
- Current status: implemented (`goose_cli`) with `GOOSE_MODE=chat` read-only isolation, `--no-session` ephemeral execution, and localhost-only production gate (`production_rejected`). Local executable availability is environment-dependent.
- Main risk: default non-chat permission modes allow file/shell tool execution unless `GOOSE_MODE=chat` is enforced.
- Source: [Goose documentation](https://block.github.io/goose/)

### Cline

- Command: `cline`
- Smoke test: `cline --plan --json --auto-approve false "Reply exactly: OK"` (guarded by `assertSafeClineArgs` forbidding `-y`, `--yolo`, and non-false `--auto-approve`)
- Auth: `cline auth`
- Current status: implemented (`cline_cli`) with `--plan --json --auto-approve false` read-only guard, `run_result` JSON envelope parsing, and localhost-only production gate (`production_rejected`). Local executable availability is environment-dependent.
- Main risk: omitting `--plan` or passing `-y` enters Act/YOLO mode.
- Source: [Cline CLI docs](https://docs.cline.bot/)

### Grok Build CLI

- Command: `grok`
- Help confirms `-p`/`--single` prompt mode and JSON/streaming output formats, but does not guarantee that `--permission-mode plan` or `--sandbox` enforces a no-write execution contract.
- Current status: not implemented. Do not execute prompts or add a chat adapter until official documentation or a safely testable contract confirms non-interactive read-only behavior.
- If revisited, explicitly forbid `--always-approve`, permission modes `acceptEdits`/`auto`/`dontAsk`/`bypassPermissions`, and tool/allow overrides until each option's behavior is verified.
- Main risk: headless single-turn mode can still expose agent tools; output format alone does not make execution read-only.

### agy CLI

- Command: `agy`
- Help confirms `--print`/`--prompt` and `--output-format` (`text`, `json`, `stream-json`), but does not guarantee that `--mode plan` prevents file or shell writes.
- Current status: not implemented. Do not execute prompts or add a chat adapter until official documentation or a safely testable contract confirms non-interactive read-only behavior.
- If revisited, explicitly forbid `--dangerously-skip-permissions`, modes `accept-edits`/`auto`, and workspace-expansion or project-creation options until each option's behavior is verified.
- Main risk: print mode is non-interactive, not proof of read-only execution.

### OpenRouter Gateway

- Adapter kind: `api_gateway`.
- Command/API: OpenAI-compatible HTTP endpoint.
- Auth: API key.
- Smoke test: low-cost configured model call after explicit user action.
- Current status: implemented as the `openrouter` API-gateway adapter; endpoint and credentials are environment-dependent.
- Main risk: hosted spend and data policy need clear UI labels.
- Source: [OpenRouter quickstart](https://openrouter.ai/docs/quickstart)

### LiteLLM Gateway

- Adapter kind: `api_gateway`.
- Command/API: self-hosted proxy or SDK.
- Auth: proxy keys and upstream provider keys.
- Smoke test: gateway health plus configured model call.
- Current status: implemented as the `litellm` API-gateway adapter; endpoint and credentials are environment-dependent.
- Main risk: virtual key and upstream key presence must not be exposed.
- Source: [LiteLLM GitHub](https://github.com/BerriAI/litellm)

### PanDev Gateway

- Adapter kind: `api_gateway`.
- Command/API: configured gateway endpoint.
- Current status: implemented as the `pandev_gateway` adapter; endpoint and credentials are environment-dependent.

## New Adapter Acceptance Criteria

Each new adapter or material change is ready for implementation only when:

- Official docs or current `--help` output confirm the command shape.
- A no-write or read-only smoke test is defined.
- Auth readiness can be checked without exposing identity.
- Sanitizer tests cover stdout, stderr, thrown errors, env values, and config/profile displays.
- Local-only guards exist for discovery, status, login, and test endpoints.
