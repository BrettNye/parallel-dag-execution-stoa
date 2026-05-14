# parallel-dag-execution-stoa

Stoa-substrate-aware overlay for [parallel-dag-execution](https://github.com/BrettNye/parallel-dag-execution).

This plugin ships **one additional agent** — `dag-implementer-stoa` — that's a sibling to the base plugin's `dag-implementer`. Same TDD-disciplined task execution contract; same `DONE` / `DONE_WITH_CONCERNS` / `NEEDS_CONTEXT` / `BLOCKED` reporting; same scope guarantees. The difference is that this variant carries five `vault.*` tools and a system prompt that knows how to use them.

## What it adds

Five tools, two behavioral hooks:

| Tool | When used |
|---|---|
| `vault.agent-memory` | Optional, at task start — pull this agent's accumulated claims scoped to the task |
| `vault.claim` | Conditional, at task completion — author a claim if a non-obvious lesson surfaced |
| `vault.agent-journal` | Optional — record tentative observations the agent isn't ready to claim |
| `vault.channel-post` | Optional, multi-controller — surface mid-task status to peers |
| `vault.recall` | Escape hatch — topic-shaped vault search beyond agent-scoped memory |

This closes the substrate's **feedback loop at dispatch time**: instead of the controller curating claims post-hoc, dispatched implementers can self-author claims inline when they learn something non-obvious. The next implementer on a related task reads those claims via `vault.agent-memory`.

## Install

Requires:
- [parallel-dag-execution](https://github.com/BrettNye/parallel-dag-execution) installed as a base
- An MCP server named `stoa` registered in `~/.claude/settings.json`, providing the `vault.*` tools (most commonly via [@stoa-mcp/cli](https://github.com/BrettNye/stoa))

Then install this plugin like any Claude Code plugin (directory source via `~/.claude/settings.json` for local installs, or GitHub source if Claude Code's plugin loader supports it).

## Use

In a DAG plan (authored via `parallel-dag-execution:writing-dag-plans`), route per-task to this implementer via the `implementer:` field:

```yaml
id: task-foo
implementer: dag-implementer-stoa   # ← routes to this agent
depends_on: []
files:
  - src/foo.ts
  - tests/foo.test.ts
status: pending
```

Tasks that don't need substrate participation can default to the base `dag-implementer`. Mix both within a single plan if you have substrate-relevant tasks alongside generic ones.

## Why a separate plugin

The base `parallel-dag-execution` plugin is designed to be substrate-agnostic — usable for any parallel DAG dispatch regardless of whether you've adopted the stoa vault. Bundling vault-specific behavior into the base plugin would force every user of parallel-dag-execution to either configure a stoa MCP server or live with broken tool references.

This overlay solves that cleanly: install the base plugin if you want generic parallel DAG dispatch; install both if you want substrate participation; reach for `dag-implementer-stoa` via routing when you need it.

## Companion projects

- [parallel-dag-execution](https://github.com/BrettNye/parallel-dag-execution) — the substrate-agnostic base plugin (required)
- [stoa](https://github.com/BrettNye/stoa) — the vault MCP server providing the `vault.*` tools (required at runtime)

## License

MIT. See [LICENSE](./LICENSE).
