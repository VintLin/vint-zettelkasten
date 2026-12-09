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

A 6-stage Agent Skills collection for turning raw articles, book highlights, transcripts, and notes into reusable, structurally linked Zettelkasten Markdown knowledge bases.

Instead of one monolithic `SKILL.md`, each stage lives in its own focused folder under [`skills/`](./skills) so source analysis, formal note writing, link auditing, and structural review never blur together.

<p align="center">
  <img src="./assets/readme/workflow.svg" width="100%" alt="6-stage Zettelkasten pipeline: source-analysis, wiki-generation, wiki-links, wiki-rank, wiki-review, wiki-writes">
</p>

## Included Skills

| Stage | Skill | Responsibility | Primary Output |
| :---: | :--- | :--- | :--- |
| **01** | [`source-analysis`](./skills/source-analysis/SKILL.md) | Analyze a single raw source (structure, claims, candidate notes, evidence) without modifying formal wiki files | `.cache/<source-id>-analysis.md` |
| **02** | [`wiki-generation`](./skills/wiki-generation/SKILL.md) | Convert the analysis handoff into permanent, reference, argument, and structure notes | `wiki/**` + `outputs/processing/<source-id>-report.md` |
| **03** | [`wiki-links`](./skills/wiki-links/SKILL.md) | Audit broken links, `supports` / `next` chains, and hierarchy rules; apply deterministic fixes only | Cleaned link blocks & audit report |
| **04** | [`wiki-rank`](./skills/wiki-rank/SKILL.md) | Perform rank-reduction analysis on a topic to identify minimal generating factors and concept boundaries | Concept boundary judgment |
| **05** | [`wiki-review`](./skills/wiki-review/SKILL.md) | Review unresolved items and topic boundaries; decide update, create, merge, split, rename, or defer | Actionable structural decisions |
| **06** | [`wiki-writes`](./skills/wiki-writes/SKILL.md) | Draft readable articles grounded in `structure-notes`, `argument-notes`, and `permanent-notes` | `outputs/writes/*.md` |

## Install & Quick Start

### Install via CLI

```bash
npx skills add VintLin/vint-zettelkasten
```

### Or sync into an existing Obsidian vault

```bash
git clone https://github.com/VintLin/vint-zettelkasten.git
```

Sync only `skills/` into your vault, keeping `raw/`, `.cache/`, `wiki/`, `outputs/`, and `archive/` inside your knowledge base repository.

### Recommended Flow

1. Place a single raw source file into `raw/`.
2. Run `source-analysis` to produce `.cache/<source-id>-analysis.md`.
3. Run `wiki-generation` to write/update formal notes in `wiki/`.
4. Run `wiki-links` to audit and deterministically repair link structures.
5. When boundaries blur, run `wiki-rank` then `wiki-review`.
6. When publishing, run `wiki-writes` to draft articles from settled judgments.

## Design Principles

- Process one raw source file at a time so provenance and judgment boundaries stay sharp.
- Always separate analysis (`.cache/`) from formal wiki writes (`wiki/`).
- Links express structural reasoning relationships (`supports` / `next`), not loose keyword similarity.
- Automate deterministic link fixes; keep semantic merges and splits under explicit review.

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
