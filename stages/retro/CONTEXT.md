# Retro

Check a finished feature against its spec, and turn what was learned into better rules. It has no number because it looks across all the stages. Keep it to a few minutes.

**Role:** Claude asks. The human answers.
**Start:** the human types `retro`, when a feature's last ticket has merged or whenever something went badly.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 02 | `../../docs/specs/[slug]-spec.md` | "User Stories" and "Changes" | What was promised, and what moved |
| Stages 04, 05 | The reports and reviews of the spec's tickets | Every round after the first, and every question | What went back, and why |
| Product | The latest `main`, running | The feature | What people really get |
| Guide | `../../docs/document-guide.md` | "Where Does This Go?" | The home for each lesson |

## Process

1. Try every story in the spec on the running product, and answer yes or no. Each "no" goes to stage 03 as a new ticket, unless the human drops the story.
2. List what went back during the build, and look for causes that repeat.
3. In one message, show both lists and ask the human two things: what surprised you when you used it, and what would you do differently?
4. Pick the lessons that would have saved the most trouble, three at most. For each, propose the exact edit and its home:

   | What happened | Where the lesson goes |
   |---------------|-----------------------|
   | Review sent back the same thing twice | The linter config, or `conventions.md` |
   | A problem got past review | `stages/05-review/references/review-checklist.md` |
   | The builder had to ask what the ticket should have said | The stage 03 contract or the ticket template |
   | The grilling missed a question that mattered | The stage 01 contract |
   | The goals look different now | `product.md` |
   | Someone had a new idea | A GitHub issue |

5. Look for one rule or step that no longer earns its place, and propose removing it.
6. After the checkpoint, make the edits on `main`. If every story is a "yes" or was dropped, set the spec's status to `finished`. Say in the commit message what was learned.
7. If a lesson would help every project, tell the human to add it to the template repo too, since changes there do not reach projects that already exist.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 5 | Each proposed edit and removal | Accept, change, or skip each one |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Every story was tried | Each has a yes or no from the running product, not from the reports |
| Lessons changed something | Each accepted lesson is an edit to a file that a later stage reads |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Lessons | The files named in step 4 | Edits in place |
| Closed spec | `../../docs/specs/[slug]-spec.md` | `Status: finished` |
