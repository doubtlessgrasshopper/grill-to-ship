@AGENTS.md

You are Claude in the Roles table above. You are also the builder in a session where the human sends you to stage 04.

## Skills and Stages

The human starts these skills by typing them. When one runs, read its contract first. Where the two differ, the contract wins.

| Skill | Contract |
|-------|----------|
| `grill-with-docs` | `stages/01-grill/CONTEXT.md` |
| `to-spec` | `stages/02-spec/CONTEXT.md` |
| `to-tickets` | `stages/03-ticket/CONTEXT.md` |
| `implement` | `stages/04-build/CONTEXT.md`, with you as the builder because the human asked |
| `wayfinder`, `triage` | `docs/agents/issue-tracker.md` |
| `setup-matt-pocock-skills` | Already done. Its output is `docs/agents/`. |

Stages 01 to 03 share one session, because the spec is written from the conversation. Every build and every review starts a fresh one.

## Agent skills

### Issue tracker

Specs and tickets are files in this repo. See `docs/agents/issue-tracker.md`.

### Triage labels

The default label names, on GitHub issues only.

### Domain docs

Single-context, with the glossary in `docs/reference/glossary.md`. See `docs/agents/domain.md`.

## In a Cloud Session

If the builder is another agent, it is not there. Push the tickets, say which one to delegate first, and leave the build to it unless the human asks you to do it. You cannot see uncommitted work on the human's computer, so ask for the build to be pushed to the ticket's branch before you review it. If the session may push only its own branch, open a pull request from that branch and say what it holds.
