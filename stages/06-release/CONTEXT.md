# 06 Release

Ship approved work to the place named in `references/runbook.md`.

**Role:** Claude prepares. The human ships.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 05 | `git log` since the last release tag | All commits, or the whole log for a first release | What is in this release |
| Tickets | `../../docs/tickets/` | The "Goal" of each ticket in those commits | What changed for users |
| Reference | `references/runbook.md` | Full file | Exact release and rollback steps |
| Commands | `../../AGENTS.md` | "Commands" | How to test |

## Process

1. On the latest `main`, confirm that nothing is uncommitted and that no approved pull request meant for this release is still open. If the runbook still says `undecided`, write its steps with the human first.
2. Run the test and lint commands on the commit to be released.
3. Write the `CHANGELOG.md` entry in words a user would understand.
4. After the checkpoint, commit the entry to `main` and follow the runbook. The human runs any step that publishes, spends money, or needs a login.
5. Do the runbook's checks on the live release, then tag the commit.
6. Fix any runbook step that turned out to be wrong or missing.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 3 | Version number, changelog entry, test result | Ship or hold |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Changelog is complete | Every ticket users would notice has a line |
| Way back is ready | The runbook's rollback steps fit this release, including any data change |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Changelog entry | `../../CHANGELOG.md` | Version, date, then Added, Changed, Fixed |
| Release tag | Git | `vX.Y.Z` |
