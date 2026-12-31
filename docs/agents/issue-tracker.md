# Issue Tracker

How the mattpocock skills use this repo. Specs and tickets are files here, not GitHub issues. Use these places wherever a skill says `.scratch/`.

| When a skill says | Do this |
|-------------------|---------|
| Publish the spec | Follow `stages/02-spec/CONTEXT.md` |
| Publish the tickets | Follow `stages/03-ticket/CONTEXT.md` |
| Fetch a ticket, or its spec | Read `docs/tickets/NNN-[slug].md`. Its `Spec` line names the spec. |
| Find the frontier | Tickets in the Ready state, as defined in `docs/tickets/CONTEXT.md` |
| Apply `ready-for-agent`, or close a ticket | Nothing. A ticket's state comes from its files and from the merge. |

## Incoming Issues

Bug reports and ideas arrive as GitHub issues, and `triage` works on them there with `gh`. An issue it marks `ready-for-agent` still needs a ticket, so take it to the stage that `CONTEXT.md` gives for it.

**PRs as a request surface: no.**

## Wayfinding Operations

For `wayfinder`, when an idea is too big to grill in one session.

- **Map:** `docs/wayfinding/[effort]/map.md`
- **Child ticket:** `docs/wayfinding/[effort]/NN-[slug].md`, numbered from `01`, with the question in the body, a `Type:` line, and a `Status:` line that says `open`, `claimed`, or `resolved`
- **Blocking:** a `Blocked by: NN, NN` line near the top. A ticket is free when every ticket it lists is `resolved`.
- **Frontier:** the `open` tickets that are free. The lowest number goes first.
- **Claim:** set `Status: claimed` and commit before any other work.
- **Resolve:** add the answer under `## Answer`, set `Status: resolved`, and add one line with a link to the map's Decisions so far.

Answers that belong to the whole project also go to their home in `docs/document-guide.md`. When the map is clear, continue at stage 02 with the map as the source.
