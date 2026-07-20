# Documentation index

Docs are grouped by purpose.

| File | Purpose |
|---|---|
| [USAGE.zh-CN.md](USAGE.zh-CN.md) | Daily Chinese setup, usage, and troubleshooting guide. |
| [VALIDATION.zh-CN.md](VALIDATION.zh-CN.md) | Real OpenCode Go and Codex validation checklist. |
| [DIAGNOSTICS.md](DIAGNOSTICS.md) | Runtime diagnostics and log interpretation. |
| [STREAMING_TIMEOUTS.md](STREAMING_TIMEOUTS.md) | Streaming timeout layers, SSE keep-alives, configuration defaults, and troubleshooting. |
| [COMPATIBILITY.md](COMPATIBILITY.md) | Compatibility scope, references, implementation mapping, and non-goals. |
| [ROADMAP.md](ROADMAP.md) | Current status, known gaps, and future validation plan. |

Also see:

| Path | Purpose |
|---|---|
| [resources/templates/](../resources/templates/README.md) | Canonical OSS agent template files (embedded by the binary at compile time). |

Normal use:

1. Read `USAGE.zh-CN.md`.
2. Use `DIAGNOSTICS.md` when something fails.
3. Use `STREAMING_TIMEOUTS.md` for long-running stream or idle-disconnect questions.

Real validation:

1. Read `USAGE.zh-CN.md`.
2. Follow `VALIDATION.zh-CN.md`.
3. Record failures with `DIAGNOSTICS.md`.

Project review:

1. Read the root `README.md`.
2. Read `COMPATIBILITY.md`.
3. Read `ROADMAP.md`.
