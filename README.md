<p align="center">
  <img src="docs/banner.svg" alt="model-router-skill — Three-Tier Model Routing for Claude Code" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude%20Code-Skill-0f172a?style=flat-square&logo=anthropic&logoColor=8b5cf6" alt="Claude Code">
  <img src="https://img.shields.io/badge/Tiers-Fable%20%E2%80%A2%20Opus%20%E2%80%A2%20Sonnet-0f172a?style=flat-square" alt="Fable Opus Sonnet">
  <img src="https://img.shields.io/badge/Guard-Quota%20Cutoff-0f172a?style=flat-square&logoColor=22d3ee" alt="Quota Guard">
  <img src="https://img.shields.io/badge/License-MIT-0f172a?style=flat-square" alt="MIT License">
</p>

<p align="center">
  <strong>Automatic three-tier model routing for Claude Code with built-in Fable quota protection.</strong><br>
  Classifies delegated work by observable complexity signals and falls back gracefully before hitting rate limits.
</p>

<p align="center">
  <a href="#routing-tiers">Routing Tiers</a> •
  <a href="#fable-usage-guard">Usage Guard</a> •
  <a href="#installation">Installation</a> •
  <a href="#customization">Customization</a> •
  <a href="#related">Related</a>
</p>

---

## Routing Tiers

Whenever work is delegated to a subagent (or invoked directly via `/model-router`), the skill evaluates observable signals — files touched, ambiguity, cross-cutting reasoning, risk, and context size — and assigns the appropriate tier:

| Tier | Model | `Agent` Alias | Boundary Policy |
| --- | --- | --- | --- |
| **Very Hard** | Fable 5.2 *(5.1 fallback)* | `fable` | Guarded by `FABLE_USAGE_CUTOFF` (`45%`). |
| **Hard / Medium** | Opus 5.5 | `opus` | Default fallback when Fable is capped or boundary is unclear. |
| **Easy / Light** | Sonnet | `sonnet` | Mechanical edits, lookups, formatting, isolated fixes. |

## Fable Usage Guard

```mermaid
flowchart TD
  A["Very-Hard Task"] --> B{"Read get_usage()<br/>5h Limit or Weekly Limit >= 45%?"}
  B -->|No / Usage Unknown| F["Dispatch to Fable"]
  B -->|Yes| O["Fall back to Opus → Sonnet"]
```

- Reads both the account's rolling **5-hour limit** and **Fable's weekly limit** via the Claude Code desktop app's `get_usage` tool.
- If **either** figure reaches `FABLE_USAGE_CUTOFF` (`45%`), very-hard tasks automatically fall back to `opus` (then `sonnet`) until usage drops below the threshold.
- Outside the desktop app where `get_usage` is unavailable, Fable remains allowed and the routing summary notes `usage unknown`.

## Installation

```bash
git clone https://github.com/Vortexyyy/model-router-skill.git ~/.claude/skills/model-router
```

Start a new Claude Code session. The skill triggers automatically during delegation and can also be called explicitly via `/model-router`.

## Customization

Everything lives in plain Markdown inside [`SKILL.md`](SKILL.md) — edit `FABLE_USAGE_CUTOFF`, the difficulty rubric, or the tier-to-model mapping table to match your environment.

> [!NOTE]
> The `Agent` tool accepts family aliases (`sonnet`, `opus`, `haiku`, `fable`) that resolve to the latest model in each family. Pin explicit model IDs only where your host supports them.

## Related

| Repository | Purpose |
| --- | --- |
| [**opus-sonnet-skill**](https://github.com/Vortexyyy/opus-sonnet-skill) | Explicit `/opus-sonnet` slash command for lightweight two-tier routing. |
| [**agent-skills**](https://github.com/Vortexyyy/agent-skills) | Five focused workflow skills for Claude Code and Codex. |

## License

MIT — see [`LICENSE`](LICENSE).
