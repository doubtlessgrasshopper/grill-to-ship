# Document Guide

Where each kind of document belongs, and when to add a new one. Each fact has one home, and every other file points to it.

## The Five Layers

An agent reads from the top and stops when it has enough.

| Layer | Question it answers | Files here | Changes | Keep it |
|-------|--------------------|------------|---------|---------|
| 0 | Where am I, and what always applies? | `AGENTS.md`, `CLAUDE.md` | Rarely | Under 80 lines, since every session pays for it |
| 1 | Where do I go? | `CONTEXT.md`, and `CONTEXT-MAP.md` for skills | When a stage is added | Under 40 lines |
| 2 | What do I do? | `stages/*/CONTEXT.md` | When a retro finds the process at fault | Under 80 lines each |
| 3 | What rules apply? | `docs/reference/`, `docs/adr/`, `docs/agents/`, `stages/*/references/` | When the project's truth changes | Under 200 lines each |
| 4 | What am I working on? | `docs/specs/`, `docs/tickets/` | Every task | One feature or ticket each |

Layer 3 is the factory and Layer 4 is the product. If a file is a rule to follow, it is Layer 3. If it is material to work on, it is Layer 4. A file that is both should be split.

## Where Does This Go?

| You want to write down | Its home |
|------------------------|----------|
| What the product is, or will not do | `docs/reference/product.md` |
| How the parts fit together | `docs/reference/architecture.md` |
| Why it was done this way | A new ADR in `docs/adr/` |
| A code or test rule | The linter config, or `docs/reference/conventions.md` if a tool cannot check it |
| What a word means here | `docs/reference/glossary.md` |
| How screens look and behave | `docs/reference/design-system.md` |
| A command to run | The Commands table in `AGENTS.md` |
| A setting's name and purpose | `.env.example` |
| What a feature does, why, and how it will work | A spec in `docs/specs/` |
| One piece of work | A ticket in `docs/tickets/` |
| A mistake review should catch | `stages/05-review/references/review-checklist.md` |
| How to ship or undo a release | `stages/06-release/references/runbook.md` |
| Where a skill should read or write | `docs/agents/` |
| An idea for someday | A GitHub issue, until someone grills it |

## Add These Only When They Hurt to Be Without

| Document | Layer | Add it when |
|----------|-------|-------------|
| `AGENTS.md` inside a subfolder | 0 | That part has its own commands or rules, as in a monorepo |
| `CONTEXT.md` inside a source module | 1 | Agents keep rereading the whole module to find their way |
| A new stage | 2 | A step keeps repeating and has its own output a human should check |
| `docs/reference/data-model.md` | 3 | Stored data is shared by several components, or needs migrations |
| `docs/reference/[service].md` | 3 | An outside API behaves in ways its own docs do not say |
| `docs/reference/security.md` | 3 | The project holds accounts, payments, or personal data |
| `skills/[name]/SKILL.md` | 3 | Several stages need the same specialist knowledge |
| `docs/wayfinding/[effort]/` | 4 | An idea is too big to grill in one session, so `wayfinder` maps it |
| `docs/research/[slug].md` | 4 | Finding the answer took real work and someone will ask again |

## Leave These Out

| Document | Because |
|----------|---------|
| Status or progress notes | Ticket files already show state. Type `status`. |
| Retro notes | Each lesson goes into the file it changes, and the commit says why |
| A list of files and folders | The folders show it, and the copy goes stale |
| A summary of another document | It becomes a second home for the same facts |

## Keeping It True

Stage 05 corrects any reference doc a change made wrong, in the same pull request as the change. A spec stays live until its feature is finished, and each change is noted in it. Finished specs, merged tickets, and accepted ADRs are records of their time, so nobody updates them afterward. A `retro` turns what each feature taught into edits to these rules.
