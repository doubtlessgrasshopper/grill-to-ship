# 05 Review

Check a build against its ticket. Then accept it, send it back, fix the ticket, or reopen the decision behind it.

**Role:** Claude, in a fresh session for each ticket.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 03 | `../../docs/tickets/NNN-[slug].md` | Full file | What was asked for |
| Stage 02 | The spec named in the ticket | The stories the ticket names | What it was for |
| Stage 04 | `../../docs/tickets/NNN-[slug].report.md` | Newest round | What the builder says happened |
| Code | `git diff origin/main...HEAD` | The whole diff, after step 1 | What really happened |
| Reference | `references/review-checklist.md` | Full file | What to look for |
| Reference | `../../docs/reference/conventions.md` | Full file | Rules the code must follow |
| Reference | `../../docs/reference/architecture.md` | Full file | Boundaries to respect, and facts to correct |
| Reference | `../../docs/reference/glossary.md` | Full file | Names to match |
| Reference | `../../docs/reference/design-system.md` | Full file, if screens changed | Look and required screen states |
| Decisions | `../../docs/adr/CONTEXT.md` | Index, then the ADRs in this area | Choices the code must respect |
| Template | `../../docs/tickets/TEMPLATE.review.md` | Full file | Shape of the output |

## Process

1. On the ticket's branch, commit the build if it is not committed yet, then merge in the latest `main`. The review covers what would really be merged.
2. If the report says `question`, answer it by editing the ticket, write a review round with the verdict `ticket updated`, and go to step 9. If the answer would change the spec, the verdict is `rethink`.
3. Compare the changed files with the ticket's scope.
4. Run the test and lint commands yourself. The report's output does not count as proof.
5. Check each acceptance criterion and note the evidence for it.
6. Read the whole diff against the checklist. For a large or risky change, also run the `mattpocock-skills:code-review` skill against `origin/main`, with the ticket as its spec and `conventions.md` as its standards.
7. Write the review round, with one verdict. Use `rethink` when the build did what the ticket says, but the spec or a decision behind it is wrong.
8. On `approved`, correct every reference doc this change made wrong.
9. Commit to the ticket's branch and push. On `approved`, open the pull request, or update the one already open. On `rethink`, close any open pull request and go to "When You Come Back" in stage 01. On the other two, send the ticket back to stage 04.
10. If an approved build still taught you something that makes the rest of the spec wrong, say so and take that to stage 01 the same way.
11. If the human overrules the verdict, change it to match, note why, and redo step 9.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 9 | The verdict and evidence, with the pull request if approved | Merge it, or overrule the verdict |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Nothing skipped | Each criterion has a pass or fail with evidence |
| Findings can be acted on | Each has a file, a line, what goes wrong, and what is needed |
| Verdict matches | `approved` has no failed criterion and no blocking finding, and `rethink` names the decision that is wrong |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Review | `../../docs/tickets/NNN-[slug].review.md` | `TEMPLATE.review.md`, one new round per review |
| Doc corrections, if any | `../../docs/reference/` | Edits in place |
| Pull request, on `approved` | GitHub, from the ticket's branch into `main` | `../../.github/pull_request_template.md` |
