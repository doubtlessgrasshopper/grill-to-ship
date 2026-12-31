# grill-to-ship

A repo template for building software with AI agents. You get grilled on your idea until nothing is left to guess. The answers become a spec, the spec becomes small tickets, one agent builds each ticket, and a different session reviews it. You decide at every step that matters.

It joins two things: the [Interpretable Context Methodology](https://github.com/RinDig/Interpretable-Context-Methodology) (ICM), which uses folders and markdown files to give an agent the right context at each step, and the [mattpocock skills](https://github.com/mattpocock/skills), which run the interview, the spec, and the tickets.

```mermaid
flowchart LR
  subgraph plan["You and Claude, one session"]
    G["01 Grill"] --> S["02 Spec"] --> T["03 Ticket"]
  end
  subgraph make["The builder"]
    B["04 Build"]
  end
  subgraph check["Claude, a fresh session"]
    R["05 Review"]
  end
  T --> B --> R
  R -->|"approved, you merge"| L["06 Release"]
  R -.->|"changes requested"| B
  R -.->|"rethink one decision"| G
```

> **Status:** new. The file links, the setup choices, and the branch steps have been tested with scripts, but no full project has been through it yet. Please open an issue when something trips you up.

## What You Need

- [Claude Code](https://code.claude.com/docs), which plans and reviews
- The mattpocock skills. `setup` offers to install them if they are missing. To use them in Claude Code cloud sessions, add them once at [claude.ai/customize/plugins](https://claude.ai/customize/plugins).
- An agent to build the tickets. The default is Gemini in the Antigravity CLI. Any coding agent that can read the repo and run commands will do, including a separate Claude Code session.
- The [GitHub CLI](https://cli.github.com), so Claude can open pull requests
- Git 2.30 or newer, if you clone this repo itself, because it uses the SHA-256 format

## Start a Project

1. Choose **Use this template**, then **Create a new repository**.
2. Open the new repo in Claude Code and type `setup`. It asks a few short questions, replaces this page with your project's own README, and deletes itself.
3. Type `/mattpocock-skills:grill-with-docs` and your first idea. The first grilling also settles the goals, stack, rules, and look, and Claude writes each answer into its place in `docs/`.

Your new README explains the rest of the stages. GitHub copies a template once, so later improvements here do not reach projects you have already made.

## How the Workflow, Skills, and ICM Fit Together

Read down for the workflow and across for the method. Each row shows what you do, the skill that runs it, and the ICM layer it reads and writes. The dashed lines are the ways back.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="setup/images/workflow-dark.png">
  <img src="setup/images/workflow-light.png" alt="Map of the six stages and the retro against ICM layers 3 and 4 and the code. Grill writes the project's rules in Layer 3. Spec and Ticket read those rules and write to Layer 4. Build writes code, tests, and a report. Review approves the work, sends it back to Build, or reopens one decision in Grill, and corrects any rule the change made wrong. Release writes the changelog and the runbook. Retro turns lessons into edits to the rules.">
</picture>

Skill names are shortened here, so type `/to-spec` as `/mattpocock-skills:to-spec`. The builder is Gemini unless you choose another agent during `setup`.

Layers 0 to 2 are not on the map because every session goes through them first. They lead it to the right stage:

<img src="setup/images/layers.png" alt="Layer 0, where am I: AGENTS.md and CLAUDE.md hold the roles, commands, branch rules, and which skill follows which contract. Layer 1, where do I go: CONTEXT.md matches what you have to a stage. Layer 2, what do I do: each stage has a contract that says what to read, the steps, when to stop for you, and where to write.">

## What Goes Where

| ICM layer | Question it answers | Files |
|-----------|--------------------|-------|
| 0 | Where am I, and what always applies? | `AGENTS.md`, `CLAUDE.md` |
| 1 | Where do I go? | `CONTEXT.md` |
| 2 | What do I do? | One contract per stage in `stages/` |
| 3 | What rules apply? | `docs/reference/`, `docs/adr/`, `docs/agents/` |
| 4 | What am I working on? | `docs/specs/`, `docs/tickets/` |

[docs/document-guide.md](docs/document-guide.md) gives every kind of document its home, and says which ones to leave out until you need them.

## Changing Your Mind

When you learn something late, only what it touches changes:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="setup/images/change-dark.png">
  <img src="setup/images/change-light.png" alt="Three steps. Reopen one decision: Claude grills you on it and whatever hangs off it. Change the live spec: it is edited in place, with a line saying what changed and why. Recut the tickets: unaffected tickets carry on, waiting ones are updated, a started one is dropped and replaced, and merged work gets a new ticket.">
</picture>

- A review can say `rethink` when the code is right but the plan was wrong. You go back over that one decision, and only the spec and tickets it touches change.
- A spec stays open to change until its feature is finished.
- When a feature's last ticket merges, type `retro`. It takes a few minutes, checks the result against the spec, and turns at most three lessons into edits to the rules.

## Where It Departs from the Skills

The skills run stages 01 to 03, and the stage contracts tell them where to write. `docs/agents/` holds what `/setup-matt-pocock-skills` would have written, so you do not need that command.

| Skill's habit | Here | Why |
|---------------|------|-----|
| The glossary is the root `CONTEXT.md` | It is `docs/reference/glossary.md`, and `CONTEXT-MAP.md` points there | ICM uses `CONTEXT.md` for routing |
| Specs and tickets go to GitHub issues or `.scratch/` | They go to `docs/specs/` and `docs/tickets/` | Every agent can read them, and reports and reviews sit beside them |
| Tickets leave out file paths, which go stale | A ticket gets exact paths once nothing blocks it | The builder works from the ticket alone, without guessing |
| `implement` builds, reviews itself, and commits | The builder builds, and Claude reviews in a fresh session | The builder should not be the only reviewer |

## Where It Departs from ICM

| ICM | Here | Why |
|-----|------|-----|
| Each stage writes to its own `output/` | Artifacts go in `docs/specs/` and `docs/tickets/` | A ticket is written, built, and reviewed in three stages, so it needs one place. Pull requests also link to it. |
| Outputs are not committed | Everything is committed | In software, the record of why is worth keeping |
| `status` checks for files in `output/` | `status` reads each ticket's newest round | Many tickets are open at once, at different stages |
| `CLAUDE.md` holds Layer 0 | `AGENTS.md` holds it and `CLAUDE.md` imports it | Agents from different companies read the same rules |
| No branching rules | One branch and one pull request per ticket | Tickets can be built at the same time, and a build can be reviewed from any machine |
| You go back by editing an earlier output by hand | A `rethink` verdict, specs that stay live, and a `retro` after each feature | Building teaches things the plan missed, and the tickets still waiting need to hear about it |
| `setup/` stays in the workspace | `setup` deletes itself at the end | A project is set up once |

Contracts, checkpoints, audits, layers, one home per fact, and line limits are unchanged.

## Bringing In an Existing Project

The template only adds files beside the code, so a mature project can take it on in steps and stop at any of them.

1. **Overlay.** Add `AGENTS.md`, `CLAUDE.md`, `CONTEXT.md`, `stages/`, and any missing templates, merging with any that exist. If the project already uses `CONTEXT.md` as a glossary, move that to `docs/reference/glossary.md` first. If its tickets are in GitHub issues or `.scratch/`, keep them there and say so in `docs/agents/issue-tracker.md`. Leave other docs where they are and point the Inputs tables at them. No code moves.
2. **Fill in as you go.** Let the next few grillings write `product.md`, `architecture.md`, and `conventions.md`. Old specs and tickets stay as history.
3. **Tidy, only if it hurts.** Merge documents when two of them disagree.

Try step 1 on one project before doing the rest.

## Credits and License

The method is by Jake Van Clief, and the skills are by Matt Pocock. This template is not an official part of either project.

It is under the [MIT license](LICENSE). A project you make from it does not have to keep that license or its notice: `setup` asks which license yours should have.
