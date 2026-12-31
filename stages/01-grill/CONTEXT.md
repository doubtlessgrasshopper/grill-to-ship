# 01 Grill

Settle the open decisions by interview, and write each answer into its home as it lands.

**Role:** Claude asks. The human decides.
**Start:** the human types `/mattpocock-skills:grill-with-docs` and the idea.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Human | The conversation, or a GitHub issue | The idea | What to grill |
| Reference | `../../docs/reference/product.md` | Full file | Goals and non-goals to test the idea against |
| Reference | `../../docs/reference/architecture.md` | Full file | What is settled, so you do not ask again |
| Reference | `../../docs/reference/conventions.md` | Full file | What is settled, so you do not ask again |
| Reference | `../../docs/reference/design-system.md` | Full file | What is settled about screens |
| Reference | `../../docs/reference/glossary.md` | Full file | Words to use and to sharpen |
| Decisions | `../../docs/adr/CONTEXT.md` | Index, then the ADRs in this area | Choices not to reopen by accident |
| Guide | `../../docs/document-guide.md` | "Where Does This Go?" | The home for each answer |

## Process

1. Look for `undecided` in `docs/reference/` and in the Commands table of `../../AGENTS.md`. If you find any, grill the project before the feature: who it is for, goals, non-goals, stack, limits, house rules, and look.
2. If the idea goes against a non-goal or an ADR, open with that.
3. Grill in rounds, as the skill describes. Use the `research` skill for facts from outside, and the `prototype` skill when a question needs something to try.
4. As each answer about the project settles, write it to its home, in place of any `undecided`. What this feature does and how it is tested stays in the conversation for stage 02.
5. If the idea turns out too big for one session, stop and suggest `/mattpocock-skills:wayfinder`.
6. After the checkpoint, commit to `main`. Stay in this session for stage 02.

## When You Come Back

When something learned later makes a decision wrong, reopen that decision and whatever depends on it, and leave the rest settled. Start from the evidence: the review that said `rethink`, or what the human saw. For a small question, call the `grilling` and `domain-modeling` skills yourself. Replace an ADR with a new one. Then go to "When You Come Back" in stage 02.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 5 | What was written where, and what is still open | Agree that you understand each other, or keep going |

## Audit

| Check | Pass Condition |
|-------|---------------|
| The human decided | Each answer came from the human, including any recommendation they accepted |
| Nothing is only in chat | Every settled answer about the project is in a file |
| No loose ends | Each decision the feature depends on is settled, or named as open |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Project answers | `../../docs/reference/` | Edits in place |
| Decisions, if any | `../../docs/adr/NNNN-[slug].md` and the index | `../../docs/adr/TEMPLATE.md` |
