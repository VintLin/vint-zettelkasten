<p align="right">
  <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="vint-zettelkasten: 6-stage Agent Skills suite for converting raw sources into linked Zettelkasten Markdown notes">
</p>

<p align="center">
  <a href="./skills"><img src="https://img.shields.io/badge/Agent_Skills-6_stages-2563EB?style=flat-square" alt="6 Agent Skills"></a>
  <img src="https://img.shields.io/badge/format-Obsidian_Markdown-16A34A?style=flat-square" alt="Obsidian Markdown">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-0F172A?style=flat-square" alt="MIT License"></a>
</p>

Turn raw articles, book highlights, transcripts, and rough notes into an interconnected Obsidian Zettelkasten knowledge base—without letting your AI dump unstructured summaries or orphan cards into your vault.

## Showcase

<p align="center">
  <img src="./assets/readme/workflow.svg" width="100%" alt="6-stage Zettelkasten pipeline: source-analysis, wiki-generation, wiki-links, wiki-rank, wiki-review, wiki-writes">
</p>

**Before (raw excerpt in `raw/`) → After (canonical permanent note in `wiki/permanent-notes/`):**

```markdown
<!-- Before: raw/20260401-eval-notes.md -->
"We thought the new agent model regressed 8%, but half the runs hit rate limits
and ran on slower runners. Always isolate infra noise before judging capability."
```

```markdown
---
id: 20260401-isolate-infra-noise-in-agent-evals
type: permanent-notes
created: 2026-04-01
---

# Isolate infrastructure noise before judging agent capability

## Summary

Capability regressions cannot be separated from rate limits or runner variance
unless environment and resource budgets are held constant across runs.

## Note

When evaluating an agent, **separate model capability from infrastructure noise**
before tuning prompts or switching models. _Without matched concurrency and
latency budgets_, an apparent score drop often reflects throttling rather than
reasoning loss.

## Links

- supports [[20260401-how-to-evaluate-agents|How to evaluate agents?]] — establishes the baseline validity check before comparing runs
- next [[20260401-disclose-eval-resource-budgets|Disclose compute and retry budgets in eval reports]] — specifies what metadata makes a run reproducible

## References

- from [[20260401-eval-notes|Eval Notes]]
```

## Features

- **Safe Two-Step Ingestion**: Analyzes one raw source into `.cache/<source-id>-analysis.md` first, keeping formal `wiki/` notes untouched until generation runs.
- **4-Layer Note Compilation**: Compiles and updates `permanent-notes`, `reference-notes`, `argument-notes`, and `structure-notes`—merging new evidence into existing cards before creating duplicates.
- **Explicit Reasoning Links**: Connects notes with `supports` and `next` chains rather than loose keyword tags, backed by deterministic Python link-audit and cleanup scripts.
- **Controlled Boundary & Rank-Reduction Reviews**: Uses `wiki-rank` and `wiki-review` to surface ambiguous merges, splits, or overlapping topics for explicit human judgment.
- **Vault-Grounded Writing**: Drafts readable articles (`outputs/writes/*.md`) directly from your curated structure, argument, and permanent notes.

## Quick Start

Install the 6-skill suite with the Skills CLI:

```bash
npx skills add VintLin/vint-zettelkasten
```

Or clone the repo and copy `skills/` into your Obsidian vault workspace:

```bash
git clone https://github.com/VintLin/vint-zettelkasten.git
```

Copyable prompts to run in your coding agent:

```text
# 1. Analyze one raw source without modifying wiki/
Use source-analysis on raw/20260401-eval-notes.md and write the handoff to .cache/.

# 2. Compile notes into wiki/ and audit links
Run wiki-generation on .cache/20260401-eval-notes-analysis.md, then run wiki-links to verify and fix deterministic link issues.

# 3. Draft an article from existing vault notes
Use wiki-writes to draft an article on "How to evaluate agents?" grounded in our structure-notes and argument-notes.
```

## Architecture & Docs

Each stage lives in its own focused skill directory under [`skills/`](./skills):

| Stage | Skill | Responsibility | Primary Output |
| :---: | :--- | :--- | :--- |
| **01** | [`source-analysis`](./skills/source-analysis/SKILL.md) | Analyze a single raw source (structure, claims, candidate notes, evidence) without modifying formal wiki files | `.cache/<source-id>-analysis.md` |
| **02** | [`wiki-generation`](./skills/wiki-generation/SKILL.md) | Convert the analysis handoff into permanent, reference, argument, and structure notes | `wiki/**` + `outputs/processing/<source-id>-report.md` |
| **03** | [`wiki-links`](./skills/wiki-links/SKILL.md) | Audit broken links, `supports` / `next` chains, and hierarchy rules; apply deterministic fixes only | Cleaned link blocks & audit report |
| **04** | [`wiki-rank`](./skills/wiki-rank/SKILL.md) | Perform rank-reduction analysis on a topic to identify minimal generating factors and concept boundaries | Concept boundary judgment |
| **05** | [`wiki-review`](./skills/wiki-review/SKILL.md) | Review unresolved items and topic boundaries; decide update, create, merge, split, rename, or defer | Actionable structural decisions |
| **06** | [`wiki-writes`](./skills/wiki-writes/SKILL.md) | Draft readable articles grounded in `structure-notes`, `argument-notes`, and `permanent-notes` | `outputs/writes/*.md` |

- **Boundaries**: Process one raw source at a time; never create orphan permanent notes; keep semantic merges and splits under explicit review (`---REVIEW---` blocks).
- **References & Scripts**: Schema and rule references live under `skills/*/references/`, and deterministic link-maintenance scripts live under [`skills/wiki-links/scripts/`](./skills/wiki-links/scripts). Keep `raw/`, `.cache/`, `wiki/`, `outputs/`, and `archive/` inside your own vault repository.

## Star History

<a href="https://www.star-history.com/#VintLin/vint-zettelkasten&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=VintLin/vint-zettelkasten&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=VintLin/vint-zettelkasten&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=VintLin/vint-zettelkasten&type=Date" />
 </picture>
</a>

## License

[MIT](./LICENSE)
