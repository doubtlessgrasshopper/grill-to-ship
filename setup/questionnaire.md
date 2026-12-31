# Setup

Read this when the human types `setup`. Ask the questions below in one message, with the defaults, so they can answer in one reply. Then do the steps under "After the Answers".

These answers only decide which files the project keeps, who builds, and its license. Who it is for, its goals, stack, rules, and look are marked `undecided`, and the first grilling settles them.

### Q1: What is the project called, and what does it do in one sentence?
- Placeholders: `{{PROJECT_NAME}}`, `{{PROJECT_SUMMARY}}`
- Files: `AGENTS.md`, `setup/project-readme.md`
- Default: the repo name. The sentence has no default.

### Q2: Does it have a screen?
- Default: yes
- If NO: delete `docs/reference/design-system.md` and the "Screens" sections of `docs/specs/TEMPLATE.md` and `docs/tickets/TEMPLATE.md`. Then delete every line that names `design-system.md` in the rest of the repo. In `AGENTS.md`, take "UI designer" out of Claude's role.

### Q3: How will it reach users: an app store, a website, a package, a device, or not released at all?
- Placeholder: `{{RELEASE_TARGET}}`
- Files: `stages/06-release/references/runbook.md`
- Default: `undecided`
- If NOT RELEASED: delete `stages/06-release/`, then every table row that names it. Take "06" out of the Roles table in `AGENTS.md`. In `docs/tickets/CONTEXT.md`, change "Stage 06, or nothing" to "Nothing".

### Q4: Which agent builds the tickets?
- Placeholder: `{{BUILDER}}`
- Files: `AGENTS.md`
- Default: Gemini (Antigravity CLI, `agy`)
- Any coding agent that can read this repo and run commands will do. If CLAUDE: write "Claude, in a session of its own", since the session that builds must not be the one that reviews.

### Q5: What license should this project have?
- Files: `LICENSE`
- Default: none, which means nobody else may reuse the code
- If NONE: delete `LICENSE`. The one here covers the template, not the project.
- If they name one: put its official text in `LICENSE`, with the year and the holder's name. Fetch a long one, such as Apache or GPL, instead of writing it from memory.

---

## After the Answers

1. Move `setup/project-readme.md` over `README.md`, which until now described the template. Then replace every placeholder and make the changes the answers call for.
2. Run this. Every placeholder is filled when it prints nothing:

   ```
   grep -rnE '\{\{[A-Z_]+\}\}' --include='*.md' --exclude-dir=setup .
   ```

3. Check that you have the `grilling` and `domain-modeling` skills. If not:
   - On the human's computer, offer to run `claude plugin install mattpocock-skills@claude-plugins-official`, which adds them for every project there.
   - In a cloud session (`CLAUDE_CODE_REMOTE` is `true`), ask the human to add Matt Pocock's skills at https://claude.ai/customize/plugins, where they may be listed as "Skills for Real Engineers", because an install made in a session is lost with it.
4. Show the human `AGENTS.md`, and make their corrections.
5. Delete the `setup` row from the Triggers table in `AGENTS.md`, and the `setup/` folder.
6. Commit to `main` and push.
7. Offer to change two GitHub settings that a template cannot carry over: allow only squash merging, with the pull request title as the commit message, and delete branches automatically after merging. If GitHub refuses, as it does in cloud sessions, tell the human to set both in the repo's Settings, under General.
8. Tell the human the next step. If the skills were only just added, they first load them: `/reload-plugins` on their computer, or a new session in the cloud. Then they type `/mattpocock-skills:grill-with-docs` and their first idea. If the whole project is too big to talk through in one session, `/mattpocock-skills:wayfinder` comes first.
