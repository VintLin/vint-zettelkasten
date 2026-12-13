---
name: wiki-review
description: Review unresolved `wiki-generation` items, theme concepts, argument boundaries, parent-question fit, missing reference notes, weak evidence, or synthesis opportunities and convert them into concrete next actions. Use when resolving processing review blocks or auditing wiki structure.
---

# Wiki Review

Use this skill for unresolved generation items and explicit structure review. It is not for routine uncertainty, open-ended curiosity, or whole-repository link auditing.

## Read First

- `references/review-rules.md`

## Input And Output

| Item | Rule |
| --- | --- |
| Input | Review blocks, usually from `outputs/processing/<source-id>-report.md`, or a named theme / argument review request. |
| Output | Actionable review results in the format defined by `references/review-rules.md`. |

## Workflow

1. Read the review blocks or named review target.
2. Inspect only affected notes and the minimum extra context needed.
3. Confirm the issue is still real; drop resolved or non-impactful items.
4. Classify each valid item, decide the next action, name affected files, and give a short reason.
5. Make the next move explicit: update, create, defer, or ask for judgment.

## Theme And Argument Reviews

When reviewing a theme concept, proposed parent question, or argument boundary:

1. Use `wiki-rank` first.
2. Convert its result into a concrete structural decision: merge, split, rename, defer, define argument range, or update notes.
3. Stress-test the decision briefly:
   - generation: does the theme or argument regenerate the notes beneath it?
   - minimality: would merging adjacent arguments lose anything important?
   - independence: can adjacent arguments vary independently?
   - predictive coverage: will new notes place cleanly without ad hoc judgment?

These checks sharpen the decision; do not turn review output into a rank essay.

## Boundaries

- Do not expand into repository-wide linting; use `wiki-links` for that.
- Do not turn ordinary open questions into review work.
- Keep outputs concrete enough for the next agent to act without reinterpretation.
