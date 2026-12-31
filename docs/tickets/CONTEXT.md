# Tickets

How this folder works. Each ticket is up to three files that sort together. Together with whether the branch is merged, they are the only record of a ticket's state.

## Files

| File | Written by | Holds |
|------|-----------|-------|
| `NNN-[slug].md` | Claude | The job |
| `NNN-[slug].report.md` | The builder | What was built, one round per build |
| `NNN-[slug].review.md` | Claude | The verdict, one round per review |

## Where to Look

The ticket is on `main`. Its report and review stay on its branch, `NNN-[slug]`, until the pull request is merged. So for each ticket with no review on `main`:

1. Run `git fetch`, then read the files on the branch, such as `git show origin/NNN-[slug]:docs/tickets/NNN-[slug].review.md`.
2. If the branch is checked out in a folder listed by `git worktree list`, read them there instead. A new report is not committed until its review starts.

## State

Compare the newest report round with the newest review round. If the report's number is higher, the report is newest. Otherwise the review is.

| Newest is | It says | State | Next |
|-----------|---------|-------|------|
| Anything | The ticket has a `Dropped` line | Dropped | Nothing |
| The ticket, with no report | A `Blocked by` ticket is not merged | Waiting | That ticket |
| The ticket, with no report | Blockers merged, `Scope: pending` | Needs scope | Stage 03 |
| The ticket, with no report | Blockers merged, `Scope: checked` | Ready | Stage 04 |
| Report | `built` | Awaiting review | Stage 05 |
| Report | `question` | Has a question | Stage 05 answers it |
| Review | `changes requested` or `ticket updated` | Back to build | Stage 04 |
| Review | `rethink` | Rethinking | Stage 01, "When You Come Back" |
| Review, on the branch | `approved` | Approved | The human merges the pull request |
| Review, on `main` | `approved` | Done | Stage 06, or nothing |

## Numbering

Three digits, one higher than the last, never reused. To drop a ticket, keep the file and add a `**Dropped:** [reason]` line under its title. If it has a branch, copy its report and review from there to `main` in the same commit, because the branch never merges and the retro needs them.
