# V2 Roadmap: Provider-Agnostic Local AI Runtime Workbench

## Purpose

V1 should ship as a Claude-first local RAG and skill workflow. V2 should keep that foundation and generalize it into a provider-agnostic local AI runtime workbench that can discover, test, select, and run multiple local AI CLIs or local model servers without exposing device-local identity or secret state.

This roadmap is a status-aware plan. The provider registry and multi-provider runtime described below are now implemented; roadmap entries distinguish shipped foundations from remaining work.

## Navigation

- [Research CLI Support Matrix](./research-cli-support-matrix.md)
- [Provider Registry Architecture](./provider-registry-architecture.md)
- [Discovery And Security Model](./discovery-and-security-model.md)
- [UI/UX Plan](./ui-ux-plan.md)
- [Adapter Backlog](./adapter-backlog.md)
- [Open Source Inspiration](./open-source-inspiration.md)
- [Test Plan](./test-plan.md)

## Current Implementation Snapshot

The V1 Claude-first foundation remains supported, and the planned V2 provider foundation has since been implemented:

- A typed provider registry includes Anthropic API, Claude Code, Tier 1 and Tier 2 CLIs, Cursor Agent, Continue, Goose, Cline, Ollama, LM Studio, OpenRouter, LiteLLM, and the PanDev gateway.
- Provider discovery, status, explicit login/test actions, activation, and sanitized summaries are integrated with Settings and the provider API.
- Chat generation uses the active provider contract; configured fallback order and capability-based candidate selection are available.
- Local provider operations remain localhost-only. Detection does not automatically activate a provider or start login/generation.
- Grok Build and agy remain deferred because their non-interactive CLI help does not establish a read-only/no-write execution contract.

Implementation status is maintained in the [adapter backlog](./adapter-backlog.md). The [support matrix](./research-cli-support-matrix.md) is research context, not a live PATH or auth report.

## Product Direction

The product direction is a local AI runtime workbench:

- Detect installed AI runtimes shallowly and safely.
- Show readiness for each runtime without leaking account or device-specific state.
- Let a user test a provider explicitly before making it active.
- Route chat generation through a common provider contract.
- Keep provider-specific auth and execution isolated inside adapters.
- Preserve a deployable API-key provider path for hosted environments.

The app should not become an arbitrary command runner. Providers must be allowlisted adapters with known commands, known auth models, deterministic smoke tests, and sanitizer coverage.

## Phase Order

### V1: Claude-First Baseline

Ship the current Claude-focused app.

Acceptance criteria:

- API-key provider remains default and deployable.
- Local Claude CLI mode is localhost-only and explicitly enabled.
- Claude profile selection is private and generic in UI/API output.
- Runtime-applied provider settings work without dev-server restart.
- Setup Doctor gives deterministic readiness checks.
- RAG index and skill QA workflows are stable enough for local users.

### V2.1: Provider Registry Foundation - Implemented

Provider registry types and read-only discovery are in place, with Claude retained as the reference adapter.

Acceptance criteria:

- New provider registry module contains typed adapters and discovery results.
- Claude adapter is ported into the registry as the reference adapter.
- Settings can show provider cards for installed and missing providers.
- Existing Claude endpoints keep working during migration.
- All provider status output passes sanitization tests.

### V2.2: Multi-CLI Smoke Tests - Implemented

Tier 1 providers expose explicit smoke-test actions through the shared provider contract.

Acceptance criteria:

- Gemini, Codex, Kiro, Copilot, Qwen, and Claude expose `Test` actions through one endpoint shape.
- Smoke tests run only after user action.
- Child-process envs are provider-specific and remove conflicting secrets where needed.
- Failures are cleanly categorized as missing executable, not signed in, permission required, provider policy blocked, timeout, or unknown.

### V2.3: Active Provider Switching - Implemented

Chat generation uses the active provider through the registry contract.

Acceptance criteria:

- `/api/chat` calls the active provider via the registry contract.
- Runtime-applied settings support all active provider keys, not only Claude.
- Existing `anthropic_api` and `claude_code_cli` settings migrate without breaking old `.env.local` files.
- Setup Doctor explains provider mismatch and smoke-test state for any active provider.

### V2.4: Local Model Servers And Gateways - Implemented

Adapters support Ollama, LM Studio, LiteLLM, and OpenRouter-style gateways.

Acceptance criteria:

- Local model servers use HTTP adapters instead of shelling out when stable APIs exist.
- API gateway adapters support model catalogs, health checks, and auth presence checks without serializing keys.
- Hosted gateway support is clearly separated from local subscription CLI support.

### V3: Routing And Orchestration - Core Implemented; Further Work Optional

The current implementation supports configured fallback order and capability tags/candidate resolution. Further routing work should be driven by validated user needs rather than rebuilding the provider foundation.

Acceptance criteria:

- Users can set fallback provider order.
- Setup Doctor can recommend a fallback without switching automatically.
- Future routing can choose providers by capability: fast answer, code edit, local-only, long-context, or cheapest API gateway.
- Observability is sanitized and bounded: provider id, status, latency bucket, error category, and smoke-test state only.

## Public Interfaces

The provider API includes these interfaces alongside the existing Claude compatibility endpoints:

- `GET /api/settings/providers`
- `GET /api/settings/providers/:providerId/status`
- `POST /api/settings/providers/:providerId/test`
- `POST /api/settings/providers/:providerId/login`
- `POST /api/settings/providers/active`

All endpoints that report device-local provider state must remain localhost-only.

## Migration Rules

- Keep `anthropic_api` and `claude_code_cli` accepted in v2 for backward compatibility.
- Add a registry-backed active provider id, but map existing env keys into that model.
- Keep v1 Claude endpoints as compatibility wrappers until the Settings UI fully moves to `AI Providers`.
- Do not auto-enable a provider because it was detected.
- Do not auto-run login or generation on page load.
- Do not store raw generated status output in persistent cache.

## Main Risks

- CLI vendors use different names for headless mode, output format, login, and tool permission flags.
- Subscription-backed CLIs may behave differently from API-key-backed modes.
- Some CLIs are agentic and can edit files or run commands if invoked with broad permissions.
- Local status commands can print account, org, token, or path details.
- Several ecosystem projects are moving quickly, so adapter implementation needs source-specific validation before coding.

## Recommended Next Work

Do not restart with V2.1: its registry, discovery, Settings integration, and provider contract already exist. Keep Grok Build and agy deferred until a vendor-documented or otherwise verifiable no-write invocation is available. For other additions, first confirm the provider's command/API contract, safe execution mode, and sanitizer coverage; then update the adapter backlog and support matrix with evidence.
