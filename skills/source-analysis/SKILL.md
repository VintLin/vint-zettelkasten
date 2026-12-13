---
name: source-analysis
description: Analyze one raw source file in a Zettelkasten wiki workflow and produce a `.cache/<source-id>-analysis.md` handoff for later note generation without writing canonical wiki notes. Use when extracting reusable claims, evidence, and fit signals from a single raw source.
---

# Source Analysis

Analyze one source file and write one handoff document under `.cache/`. This skill stops before formal wiki generation, final argument ordering, and archival.

## Read First

- `references/output-schema.md`

Search existing notes only when needed for duplicate, update, reference-note, or argument-fit judgment:

- `wiki/permanent-notes/`
- `wiki/argument-notes/`
- `wiki/structure-notes/`
- `wiki/reference-notes/`

## Input And Output

| Item | Rule |
| --- | --- |
| Input | One source file, usually under `raw/`. Prefer the next pending file unless the user names one. |
| Output | `.cache/<source-id>-analysis.md` |
| `source-id` | Source filename without extension. |

## Workflow

1. Fix the active unit: exactly one source file.
2. Build a source map before extraction:
   - core content: main argument paragraphs
   - support content: evidence, examples, metrics, side explanations
   - noise / annex: navigation, related links, product chrome, repeated boilerplate, clipped fragments
3. Record the source thesis, section map, useful reopening cues, and any boundary decision that excludes noisy material.
4. Extract reusable material: concepts, claims, evidence strength, tensions, source links, citations, timestamps, images, stable named items, and candidate raw note units.
5. Judge wiki fit as hypotheses only:
   - create or update permanent note
   - repeat, extend, correct, narrow, or challenge existing note
   - related argument candidates
   - possible new argument when no fit exists
   - possible reference note for stable named items
6. Write the handoff using `references/output-schema.md`.

## Boundaries

- Do not write notes into `wiki/`.
- Do not archive the source.
- Do not decide final `supports` / `next`, exact insertion positions, or structure placement.
- Do not silently drop useful source links, citations, images, or reopening cues.
- Do not promote annex material, related-post blocks, navigation text, or product how-to fragments into core claims unless the user explicitly wants that.
- Do not use low-information scaffolding such as “这条笔记回答的问题是：”, “回答：”, or “这条链处理……”.
- If no suitable argument target exists, say so explicitly in the analysis file.

## Completion Test

The task is complete only when `.cache/<source-id>-analysis.md` exists, follows the schema, preserves enough source evidence for `wiki-generation`, and states candidate permanent / argument / reference-note signals clearly.
