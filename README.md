# Claude Marketplace

A Claude Code marketplace for project supervision, development workflows, and coding agent orchestration. Plugins are fetched from their source repositories.

## Install

In Claude Code, add the marketplace once:

```text
/plugin marketplace add https://github.com/Ranteck/claude-marketplace.git
```

| Plugin | What it does | Source repository | Install |
| --- | --- | --- | --- |
| `project-supervisor` | Bundles Orca supervision, orchestration agents, handoffs, intent workflows, and tools for unattended work. | [Ranteck/project-supervisor](https://github.com/Ranteck/project-supervisor) | `/plugin install project-supervisor@ranteck` |
| `handoff-clear` | Prepares a short handoff prompt to resume work after `/clear` or in a fresh session. | [Ranteck/project-supervisor](https://github.com/Ranteck/project-supervisor/tree/main/handoff-clear) | `/plugin install handoff-clear@ranteck` |
| `orquestar` | Plans and reviews in the main session while delegating work to Haiku and Sonnet subagents. | [Ranteck/project-supervisor](https://github.com/Ranteck/project-supervisor/tree/main/orquestar) | `/plugin install orquestar@ranteck` |
| `supervisar` | Coordinates parallel project orchestrators from a single Orca supervisor session. | [Ranteck/project-supervisor](https://github.com/Ranteck/project-supervisor/tree/main/supervisar) | `/plugin install supervisar@ranteck` |
| `ai-native-sdlc` | Guides approvals for intent, spec, and plan, and loads project intent on session start. | [Ranteck/project-supervisor](https://github.com/Ranteck/project-supervisor/tree/main/ai-native-sdlc) | `/plugin install ai-native-sdlc@ranteck` |
| `jam-noctura` | Runs approved work unattended, schedules wake-ups after quota resets, and checks for active sessions before shutdown. | [Ranteck/project-supervisor](https://github.com/Ranteck/project-supervisor/tree/main/jam-noctura) | `/plugin install jam-noctura@ranteck` |
| `graph-engineer` | Uses Claude to design and arbitrate while Codex implements, reviews, and fixes code by default. | [Ranteck/graph-engineer](https://github.com/Ranteck/graph-engineer) | `/plugin install graph-engineer@ranteck` |
| `writer-anti-ai` | Edits academic and essay prose to remove the tics of AI-generated text, without promising to evade AI detectors. | [Ranteck/writer-anti-ai](https://github.com/Ranteck/writer-anti-ai) | `/plugin install writer-anti-ai@ranteck` |

## Plugin notes

- Choose one installation of `project-supervisor`: this marketplace or its own marketplace. Keep its standalone components out of the same profile to avoid duplicate skills and hooks. Installing the same plugin from this marketplace and from its own marketplace (for example `orquestar`) loads only one of them.
- For the full supervision workflow, install `project-supervisor`. Standalone `supervisar` also needs `ai-native-sdlc` and `handoff-clear` from this marketplace. Their paths are resolved from the `installPath` that `claude plugin list --json` reports, because the fallbacks in `supervisar` look for bundle paths and `handoff-clear@supervisar`.
- `supervisar` requires [Orca](https://github.com/stablyai/orca) and the Orca plugin [`supervisar-orca`](https://github.com/Ranteck/supervisar-orca), which is not in this catalog.
- `jam-noctura` (also bundled in `project-supervisor`) is Linux only: it shuts down with `shutdown -P`. Its `despertador-limite` skill reads the Claude OAuth token from the profile's `.credentials.json` to query usage.
- Several skills (`ai-native-sdlc`, `orquestar`, `supervisar`, `jam-noctura`, `handoff-clear`) and the text of the intent hook are in Spanish.
- The `supervisar` and `handoff-clear` manifests pin `version` to `0.1.0`. Existing installations receive updates only after that version changes.
- Invoke Graph Engineer with `/graph-engineer:graph-engineer`. Its default backend requires an authenticated OpenAI Codex plugin. Follow the setup commands and check for `Status: ready`. [Graph Engineer prerequisites](https://github.com/Ranteck/graph-engineer/blob/develop/skills/graph-engineer/SKILL.md#prerequisite)

## House Rules

[House Rules](https://github.com/Ranteck/house-rules) is distributed as a pair of Claude Code rule files. Run the installer in your shell:

```sh
curl -fsSL https://raw.githubusercontent.com/Ranteck/house-rules/main/install.sh | sh
```

The installer adds `@HOUSE-RULES.md` and `@AI-NATIVE-SDLC.md` imports to your profile's `CLAUDE.md`. Start a new Claude Code session to load them.

Each run replaces `HOUSE-RULES.md` and `AI-NATIVE-SDLC.md` in your profile (`${CLAUDE_CONFIG_DIR:-~/.claude}`) without a backup, so put your own changes in `CLAUDE.md`, not in those files. The rules apply to every project. `AI-NATIVE-SDLC.md` is in Spanish.

## License

[MIT](LICENSE)
