# examples/

This directory contains both definition sources (inputs to the CLI) and generated
outputs (produced by running the CLI), organized as follows:

## Definition directories (source — pass to `--definitions-dir`)

| Directory | Resource type | CLI subcommand |
| --- | --- | --- |
| `agents/` | Subagent definitions | `subagent translate` |
| `skill-definitions/` | Skill definitions | `skill translate` |
| `mcp/` | MCP config definitions | `mcp translate` |
| `plugin-definitions/` | Plugin bundle definitions | `plugin translate` |
| `prompts/` | Prompt-append files referenced by agent definitions | (input only, not passed to `--definitions-dir`) |

> **Note:** `agents/` and `mcp/` do not carry a `-definitions` suffix (unlike
> `skill-definitions/` and `plugin-definitions/`). This is a historical
> inconsistency; all four definition directories above are valid `--definitions-dir`
> inputs for their respective subcommands.

## Generated output directories (produced by the CLI — specified via `--output-dir`)

| Directory | Produced by |
| --- | --- |
| `skills/` | `skill translate --definitions-dir skill-definitions --output-dir skills` |

The generated directories are checked in as small reference artifacts so readers
can see what the CLI produces without running it locally.

Only `skills/` is checked in. The other definition directories also produce
output, but it is not checked in. Run the commands below to generate it; each
writes target-specific files under `<output-dir>/<target>/...`, where `<target>`
is `claude`, `codex`, or `copilot`:

| Definition directory | Command | Generated paths (relative to `--output-dir`) |
| --- | --- | --- |
| `agents/` | `subagent translate --definitions-dir agents --output-dir generated` | `claude/agents/repo-explorer.md`, `codex/agents/repo-explorer.toml`, `copilot/agents/repo-explorer.agent.md` |
| `mcp/` | `mcp translate --definitions-dir mcp --output-dir generated` | `claude/mcp/openai-docs.json`, `codex/mcp/openai-docs.toml`, `copilot/mcp/openai-docs.json` |
| `plugin-definitions/` | `plugin translate --definitions-dir plugin-definitions --output-dir generated` | `claude/plugins/hello-bundle/`, `codex/plugins/hello-bundle/`, `copilot/plugins/hello-bundle/` (each with its plugin manifest), and `codex/marketplace.json` |

Plugin bundles collect the subagent, skill, and MCP outputs that were generated into the same
`--output-dir`, so run the `agents/`, `skill-definitions/`, and `mcp/`
translations first.
