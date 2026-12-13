---
name: wiki-generation
description: Compile one `.cache/<source-id>-analysis.md` handoff into canonical Zettelkasten wiki notes, processing reports, and archive state across permanent, reference, argument, and structure layers. Use when turning a source-analysis handoff into formal wiki notes.
---

# Wiki Generation

Read one source-analysis handoff and complete note compilation: notes, chains, structure placement, report, and archive state.

## Read First

- `references/generation-rules.md`

## Input And Output

| Item | Rule |
| --- | --- |
| Input | One `.cache/<source-id>-analysis.md` |
| Wiki output | Created or updated notes under `wiki/` |
| Report | `outputs/processing/<source-id>-report.md` |
| Archive | Move source to `archive/`; move analysis to `archive/.cache/` |

## Workflow

1. Load one handoff. Reopen the raw source only if the handoff is insufficient for basic content extraction.
2. Decide edit scope across permanent, reference, argument, and structure notes.
3. Create or update permanent notes: one reusable claim, distinction, method, step, or question per note. Update when the source adds wording, evidence, caveat, example, correction, or provenance for the same claim.
4. Create or update reference notes only for stable named items: books, frameworks, methods, models, acronyms, or long-lived coined terms.
5. Place permanent notes into argument notes by argument fit, not topic similarity. The handoff provides candidates; this step decides insertion order, branch shape, and `supports` / `next`.
6. Attach every new or updated argument note to at least one relevant structure note. Structure notes collect argument notes only.
7. Write `outputs/processing/<source-id>-report.md`, including review blocks only for issues that cannot be resolved stably.
8. Move the processed source into `archive/` and the analysis file into `archive/.cache/`.

## Boundaries

- Do not create orphan permanent notes.
- Do not leave new argument notes unattached to structure notes.
- Do not attach structure notes to structure notes or permanent notes.
- Do not treat `source-analysis` candidate links as final chain instructions.
- Do not use `wiki/reference-notes/` as an entrance layer, argument container, or excerpt pile.
- Do not silently drop source links, citations, or useful images.
- Do not use natural-language reference labels such as `来源文件：`, `来源链接：`, or `主题来源：`; normalize to `from` / `references` / `url`.
- Do not use `related_pattern` or other pseudo-structural link labels inside reference notes.

## Argument Title Rules

- Argument notes are stable parent questions or parent claims with readable reasoning chains, not topic buckets.
- Prefer short, natural reader questions such as `如何提升编程能力？`, `如何沉淀经验？`, `创作如何发生？`.
- Put qualifiers, edge cases, and narrowed conclusions into `## Summary` and evidence items, not into the title unless unavoidable.
- Avoid double-question titles, definition-plus-comparison titles, process-description titles, abstract mechanism names, and analyst jargon.

## Completion Test

The pass is complete only when needed notes are updated, new notes are chained, affected arguments are attached to structure notes, provenance remains visible, the report exists, and source plus analysis are archived.
