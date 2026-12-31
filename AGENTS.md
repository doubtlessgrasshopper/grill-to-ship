# {{PROJECT_NAME}}

{{PROJECT_SUMMARY}}

Work moves through numbered stages. Each stage has a contract that says what to read, what to do, and what to write. Find your stage in `CONTEXT.md`, then follow its contract.

## Map

| Path | Holds |
|------|-------|
| `CONTEXT.md` | Task routing: which stage to start at |
| `stages/` | One contract per stage |
| `docs/reference/` | Rules that stay true across tasks |
| `docs/adr/` | Decisions and why they were made |
| `docs/agents/` | Where skills read and write in this repo |
| `docs/specs/` | One spec per feature |
| `docs/tickets/` | Tickets, build reports, and reviews |

## Roles

| Who | Role | Stages |
|-----|------|--------|
| Claude | Architect, UI designer, reviewer | 01, 02, 03, 05, 06 |
| Builder: {{BUILDER}} | Implementer | 04 |
| Human | Decides at every checkpoint | All |

- **Claude** writes specs, ADRs, tickets, and reviews. It writes feature code or tests only when the human asks. Tiny changes, prototypes, and docs are fine.
- **The builder** builds one ticket at a time, changes only the files in its scope, leaves the work uncommitted on the ticket's branch, and writes the report beside the ticket.

## Branches

- Reference docs, ADRs, specs, tickets, and direct fixes are committed to `main`.
- Each ticket is built and reviewed on its own branch, `NNN-[slug]`, made from the latest `main`.
- Each ticket gets one pull request, titled `NNN: [goal]`. Claude opens it when the review says `approved`. The human squash-merges it, so `main` gains one commit per ticket.

## Commands

| To | Run |
|----|-----|
| Install | undecided |
| Run | undecided |
| Test | undecided |
| Lint | undecided |

## Triggers

| Keyword | Action |
|---------|--------|
| `setup` | Follow `setup/questionnaire.md` |
| `status` | List every ticket's state using `docs/tickets/CONTEXT.md`, then any `approved` spec that has no tickets yet, or whose tickets are all Done or Dropped and so needs a `retro` |
| `retro` | Follow `stages/retro/CONTEXT.md` |

## Rules

- Load what your stage's Inputs table lists. Go wider only when the task forces it, and say so.
- Every fact has one home. Before you create a document, find its home in `docs/document-guide.md`.
- `CONTEXT.md` files hold routing only. Domain terms go in `docs/reference/glossary.md`.
- Learn patterns from `docs/reference/` and the current code. Finished specs and merged tickets are history.
- Going back is normal. When something you learn makes an earlier decision wrong, say so and use the way back in `CONTEXT.md`. Do not build around it.

## Definition of Done

A ticket is done when every acceptance criterion is met, Claude has rerun the tests and lint and they pass, the newest review says `approved`, any reference doc the change made wrong is corrected, and the pull request is merged.
