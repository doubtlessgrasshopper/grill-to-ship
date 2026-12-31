# {{PROJECT_NAME}}

{{PROJECT_SUMMARY}}

## Install and Run

The commands are in the Commands table in [AGENTS.md](AGENTS.md).

## How Work Happens Here

The skills below are the [mattpocock skills](https://github.com/mattpocock/skills). Each person adds them once per computer, by typing `/plugin install mattpocock-skills` in Claude Code. For cloud sessions, add them at [claude.ai/customize/plugins](https://claude.ai/customize/plugins).

| Stage | You | Then |
|-------|-----|------|
| 01 Grill | Type `/mattpocock-skills:grill-with-docs` and your idea | Answer until nothing is open. Claude writes the answers into `docs/`. |
| 02 Spec | In the same session, type `/mattpocock-skills:to-spec` | Approve the spec |
| 03 Ticket | In the same session, type `/mattpocock-skills:to-tickets` | Approve the list. Claude gives you a prompt for each ready ticket. |
| 04 Build | Paste that prompt into the builder, one fresh session per ticket. [AGENTS.md](AGENTS.md) says which agent that is. | It leaves a report beside the ticket |
| 05 Review | In a fresh Claude Code session, ask for a review of the ticket | Merge the pull request, or see it go back to stage 04. After a merge, type `status` to see which tickets it freed. |
| 06 Release | Ask Claude to follow `stages/06-release/CONTEXT.md` | Decide, and run the steps that publish |

Every stage writes a plain file you can edit before the next one reads it. Bugs and small changes start at stage 03. [CONTEXT.md](CONTEXT.md) shows where everything else starts.

**Changing your mind is part of the process.** When building or using something shows that an earlier decision was wrong, say so in Claude Code. You go back over that one decision, the spec gets updated, and the tickets not built yet follow it. When a feature's last ticket merges, type `retro`: a few minutes to check the result against the spec and turn what you learned into better rules.

To see where things stand, type `status` in Claude Code. To find where a document belongs, see [docs/document-guide.md](docs/document-guide.md).

The structure follows the [Interpretable Context Methodology](https://github.com/RinDig/Interpretable-Context-Methodology) by Jake Van Clief. The skills are by Matt Pocock.
