# opencode-go-models

A configuration-only [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)
plugin that wires up the **OpenCode Go** provider and lets subagents run on cheap
**DeepSeek Flash** models for routine, high-volume tasks.

## Why

DeepSeek V4 Pro is great for planning, architecture, and review — but expensive
for mechanical work. OpenCode Go exposes much cheaper Flash models. This plugin
lets your top-level agent stay on Pro while handing routine work to Flash
subagents, cutting token cost without losing quality where it matters.

## What it does

The bundle overrides three shipped Host rows by `id`:

| Row | Effect |
| --- | --- |
| `llm-pi-ai` | Declares the `opencode-go` provider and its models |
| `agent-default-model` | Sets the default parent model to `deepseek-v4-pro` |
| `subagent-model-selection-settings` | Enables subagent model selection and allows Flash routes |

Models registered:

- `deepseek-v4-pro` — parent model
- `deepseek-v4.1-flash` — cheap Flash (text + image)
- `deepseek-v4.1-flash-free` — free Flash (text + image)
- `deepseek-v4.1-flash-fast` — fast Flash

## Install

The plugin does **not** store your API key. Supply `OPENCODE_GO_API_KEY` on each
machine first (environment variable or `~/.dsh/.credentials.yaml`), then install:

```bash
dsh plugin --profile desktop add opencode-go-models
# or from a local checkout:
dsh plugin --profile desktop add /path/to/opencode-go-models
```

Restart DSH, then **open a new chat**. Subagent model selection is recorded per
session at creation time, so it applies to new top-level sessions only.

## Verify

In a new session, ask the agent to run `list_subagent_models` — you should see
the Flash models — or delegate a test task to `deepseek-v4.1-flash`.

## Configuration

Everything lives in `cordis.patch.yml`. Edit the model list there to add or
remove Flash routes.

## License

[MIT](LICENSE)
