# 02 Spec

Write up what the grilling settled as one spec that can be cut into tickets.

**Role:** Claude.
**Start:** the human types `/mattpocock-skills:to-spec`, in the session that did stage 01.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 01 | This conversation, or a finished map in `docs/wayfinding/` | All of it | The decisions to write up |
| Reference | `../../docs/reference/glossary.md` | Full file | The words to use |
| Reference | `../../docs/reference/architecture.md` | Full file | Boundaries the spec must fit |
| Reference | `../../docs/reference/design-system.md` | Full file, if screens change | Look and required screen states |
| Decisions | `../../docs/adr/CONTEXT.md` | Index, then the ADRs in this area | Choices already settled |
| Code | The modules this touches | Public interfaces first | How it works today |
| Template | `../../docs/specs/TEMPLATE.md` | Full file | Shape of the output |

## Process

1. If you have neither the conversation nor a finished map, go back to stage 01. A spec written without them is a guess.
2. Propose the seams the tests will go through: the fewest you can, at the highest level, and existing ones first.
3. Write the spec from the template. It names modules and interfaces, while exact paths wait for the tickets.
4. Compare it with the conversation. Add any decision it misses, and take out anything nobody decided.
5. After the checkpoint, set its status to `approved` and commit to `main`. Stay in this session for stage 03.

## When You Come Back

A spec is live until its status is `finished`. To change a live one, edit it directly and skip the skill. Keep the story numbers: add new stories at the end, and mark a removed one `Removed`. Add a line to "Changes" with the date, what changed, and what taught you that. Get the change approved, commit it, then go to "When You Come Back" in stage 03.

A `finished` spec is history. Write a new spec instead.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 2 | The seams | Agree, or move them |
| 4 | The spec, and anything still open | Approve, or go back to grilling |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Nothing is invented | Each decision traces to the grilling, a reference doc, or the code |
| Stories are checkable | Each numbered story can be answered yes or no by using the product |
| Failure is designed | Each outside call and user input has a stated failure behavior |
| Decisions agree | Nothing goes against an accepted ADR, unless a new ADR replaces it |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Spec | `../../docs/specs/[slug]-spec.md` | `../../docs/specs/TEMPLATE.md` |
