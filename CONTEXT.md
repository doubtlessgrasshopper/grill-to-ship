# Task Routing

Find the row that matches what you have. Open that contract and nothing else yet.

| You have | Go to |
|----------|-------|
| A new project, idea, or feature | `stages/01-grill/CONTEXT.md` |
| An idea too big to talk through in one session | `docs/agents/issue-tracker.md`, "Wayfinding Operations" |
| A finished grilling or map | `stages/02-spec/CONTEXT.md` |
| An approved spec | `stages/03-ticket/CONTEXT.md` |
| A `pending` ticket whose blockers have merged | `stages/03-ticket/CONTEXT.md` |
| A small change that needs no decision and fits in one ticket | `stages/03-ticket/CONTEXT.md` |
| A bug | Find the cause first, with the first four phases of the `diagnosing-bugs` skill. Then `stages/03-ticket/CONTEXT.md` |
| A ready ticket, or a review sending one back | `stages/04-build/CONTEXT.md` |
| A build report with no review of that round | `stages/05-review/CONTEXT.md` |
| A discovery that makes a decision or an unfinished spec wrong | `stages/01-grill/CONTEXT.md`, "When You Come Back" |
| A feature whose tickets are all done | `stages/retro/CONTEXT.md` |
| Approved work to ship | `stages/06-release/CONTEXT.md` |
| A typo, docs, or config fix | Make the change directly on `main` |

## Shared Resources

| Resource | Location | Contains |
|----------|----------|----------|
| Product | `docs/reference/product.md` | Who it is for, goals, non-goals |
| Architecture | `docs/reference/architecture.md` | Stack, components, boundaries |
| Conventions | `docs/reference/conventions.md` | Code and test rules the linter cannot check |
| Design system | `docs/reference/design-system.md` | Look, screen states, accessibility |
| Glossary | `docs/reference/glossary.md` | What this project's words mean |
| Decisions | `docs/adr/CONTEXT.md` | One line per decision, to pick which to read |
| Document guide | `docs/document-guide.md` | Where each kind of document belongs |
