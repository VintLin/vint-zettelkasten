---
name: wiki-writes
description: Write a readable essay or article from an existing Zettelkasten wiki using structure notes, argument notes, and permanent notes instead of raw files or broad repository search. Use when drafting an essay grounded in existing wiki notes.
---

# Wiki Writes

带着一个观点出发，在写的过程中把它想透。输出到 `outputs/writes/`。

## Read First

- [`references/writing-style.md`](references/writing-style.md) — Markdown/ASCII contract, frontmatter header, and voice/prose rules.

## Source Rules

Use the current wiki structure first. Do not start from `raw/`, `archive/`, or broad repository text search.

```text
用户需求 -> 主题或元问题 -> argument-notes -> permanent-notes -> 写作
```

- `structure-notes`: theme entrances · `argument-notes`: reasoning skeletons · `permanent-notes`: main writing material · `reference-notes`: auxiliary context only.
- If no suitable theme or parent question exists, say the wiki lacks enough support instead of forcing an essay.

## Workflow

### 1. Collect material package
1. Parse the user's theme, action, object, and constraints.
2. Match `wiki/structure-notes/*.md` by title and `## Summary` (or match `wiki/argument-notes/*.md` directly for a parent question).
3. Screen only the arguments listed in the matched structure note's `## Note`, pick `1–2` argument notes, and select `4–8` relevant `wiki/permanent-notes/*.md` from their evidence links.
4. State the material package (one-sentence core, matched theme/parent question, selected arguments, selected permanent notes) before drafting.

### 2. Draft and refine
1. Find one core claim grounded in the selected permanent notes; attack it ("if this is true, why...?") using support, counterexample, or fracture.
2. Build one load-bearing analogy (preferably from computer systems when structurally accurate).
3. Draft a continuous essay (~1000 Chinese characters) following [`references/writing-style.md`](references/writing-style.md), hiding the argument skeleton inside prose.
4. Polish with the spoken-language test: would this be said to a smart friend? If the core splits or lacks support, stop and report instead of forcing an essay.

### 3. Finalize and report
Scan against [`references/writing-style.md`](references/writing-style.md) (Markdown/ASCII constraints, zero translation tone, zero repeated/unsupported claims, genuine insight gained during writing), write to `outputs/writes/{YYYYMMDDTHHMMSS}_{标题关键词}_write.md`, and report the output path plus the material chain used.

## Completion Test

Complete only when the essay file exists in `outputs/writes/`, passes the style/Markdown contract, and the handoff lists the exact theme, argument notes, and permanent notes used.
