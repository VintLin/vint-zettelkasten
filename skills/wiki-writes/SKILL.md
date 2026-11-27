---
name: wiki-writes
description: Use when Codex needs to write an essay or readable article from an existing Zettelkasten wiki, using structure notes, argument notes, and permanent notes as the source material instead of raw files or broad repository search.
user_invocable: true
version: "5.4.0"
---

# 写作引擎

带着一个观点出发，在写的过程中把它想透。输出到 `outputs/writes/`。

## Markdown And Output Contract

- 加粗用 `**bold**`，不要用 Org-mode 单星号。
- 标题从 `#` 开始，不跳级；默认只用一个一级标题。
- 正文默认不加小标题，除非用户明确要求分节。
- 图表只用 ASCII 字符：`+ - | / \ > < v ^ * = ~ . : # [ ] ( ) _ , ; ! ' "` 和空格。
- 文件名：`{date +%Y%m%dT%H%M%S}_{标题关键词}_write.md`
- 输出目录：`outputs/writes/`

File header:

```markdown
---
title: {标题}
date: {YYYY-MM-DD Day HH:MM}
tags:
  - write
identifier: {YYYYMMDDTHHMMSS}
author: Vint
---

# {标题}
```

## Source Rules

Use the current wiki structure first. Do not start from `raw/`, `archive/`, or broad repository text search.

Fixed material path:

```text
用户需求 -> 主题或元问题 -> argument-notes -> permanent-notes -> 写作
```

- `structure-notes` are theme entrances.
- `argument-notes` are reasoning skeletons.
- `permanent-notes` are the main writing material.
- `reference-notes` are auxiliary context only.
- If no suitable theme or parent question exists, say the wiki lacks enough support instead of forcing an essay.

## Material Collection

Before drafting:

1. Parse the user's theme, action, object, and constraints.
2. Match `wiki/structure-notes/*.md` by title and `## Summary`; if the user asks a parent question directly, match `wiki/argument-notes/*.md`.
3. If a structure note matched, only screen the arguments listed in its `## Note`.
4. Pick the most relevant `1-2` argument notes.
5. From their evidence links, pick `4-8` relevant `wiki/permanent-notes/*.md`.
6. State the material package: one-sentence core, matched theme or parent question, selected arguments, selected permanent notes.

Only draft after this package is tight enough.

## Writing Process

1. Find the core: one claim worth writing, grounded in the selected permanent notes.
2. Attack the core: ask “if this is true, why...?” and use selected notes for support, counterexample, or fracture.
3. Build one load-bearing analogy, preferably from computer systems when structurally accurate.
4. Draft a continuous essay around 1000 Chinese characters. Hide the argument skeleton inside prose; do not list notes as an outline.
5. Polish with the spoken-language test: would this be said to a smart friend? If not, rewrite.

If the core splits into multiple cores, choose one. If it cannot be supported, report that there is no article to write from the current material.

## Voice And Shape

- One person thinking in public: not teaching, lecturing, chatting, or doing meta-commentary.
- Write to one concrete peer; do not invent personal experience, group authority, or trend-chasing.
- Prefer real uncertainty over vague hedging: `大概 70%` beats `可能`.
- Chinese should not feel translated: use direct verbs, cut inflated nouns, passive phrasing, mechanical connectors, and English sentence shape.
- Computer systems can be native metaphor when structurally accurate: cache invalidation, interrupts, virtual memory, scheduling, storage hierarchy, protocols.
- One essay, one core; each paragraph adds one cognitive increment.
- Start with a concrete scene or quiet friction-making judgment. End with a final discovery or open door, not a summary.
- Delete generic assistant prose, slogans, frameworks, formulaic negation, and quote-like punchlines.

## Finalization

After drafting, scan for:

- Markdown and ASCII constraints
- material chain actually used
- translation tone
- repeated arguments
- unsupported claims
- whether the writing process found something not obvious at the start

Then write the file, report its path, and briefly report the material chain: matched theme or parent question, arguments used, and permanent notes used.
