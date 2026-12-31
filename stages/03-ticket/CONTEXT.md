# 03 Ticket

Cut a spec, bug, or small change into tickets that the builder can build without guessing.

**Role:** Claude.
**Start:** for a spec, the human types `/mattpocock-skills:to-tickets` in the same session. For a bug or small change, start at step 1.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 02 | `../../docs/specs/[slug]-spec.md` | Full file | What to cut up |
| Or the human | The bug's cause, the small change, or a triaged issue | All of it | Work that skipped 01 and 02 |
| Reference | `../../docs/reference/conventions.md` | Full file | Rules to name in the ticket |
| Code | Every file you will put in scope | Full files | Real paths, names, and signatures |
| Rules | `../../docs/tickets/CONTEXT.md` | "Files" and "Numbering" | Where files go and how they are named |
| Template | `../../docs/tickets/TEMPLATE.md` | Full file | Shape of the output |

## Process

1. Cut the work into vertical slices: each one a thin, complete path that someone could see working. If nothing is built yet, the first is a skeleton: an empty project where every command in `../../AGENTS.md` works and one test passes.
2. Set `Blocked by` wherever a ticket needs another's result or both change the same file.
3. After the checkpoint, write one ticket per slice. Copy in the facts the builder needs, since it reads the ticket and not the spec. For a bug, give the cause and the steps to reproduce it, and make the first criterion a test that fails today.
4. Set the scope of each ticket that nothing blocks: fill in Files in Scope and Interfaces from today's code, and mark it `Scope: checked`. Leave both sections of the others empty and mark them `Scope: pending`, because the tickets before them will change the code.
5. Commit to `main` and push, since every build branch starts there. Say which to delegate first and which can run at the same time, each in its own git worktree. Give the prompt to paste: `Follow stages/04-build/CONTEXT.md for ticket NNN.`

**When a pending ticket's blockers have all merged:** do steps 4 and 5 for it, from the new `main`.

## When You Come Back

After a live spec changes, compare every one of its tickets with the changed stories:

| The ticket is | Do this |
|---------------|---------|
| Not affected | Leave it |
| Affected, with no branch yet | Edit it, then do step 4 for it |
| Affected, with a branch | Drop it as `../../docs/tickets/CONTEXT.md` says, close its pull request, and write a new ticket that says what to reuse from the old branch |
| Affected, and merged | Write a new ticket that changes the result |
| No longer needed | Drop it |
| Missing, for a new story | Write one |

Point any `Blocked by` that names a dropped ticket at its replacement, or remove it. Then do step 5.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 2 | Each ticket's title, what it delivers, and what blocks it | Approve, merge, split, or cut |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Spec is covered | Every story in the spec is named by at least one ticket that is not dropped |
| Stands alone | In a `checked` ticket, every type, path, and value the builder needs is in it or in a file it lists |
| Paths are real | Each file in scope exists today or is marked `new` |
| No collisions | No two tickets that can run at the same time share a file |
| Criteria are checkable | Each one names a command to run or a behavior to see |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Tickets | `../../docs/tickets/NNN-[slug].md` | `../../docs/tickets/TEMPLATE.md` |
