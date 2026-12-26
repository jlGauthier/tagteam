# Setting up tagteam in a project

1. If the repo root has no `.tagteam/` yet, copy this skill's `setup/.tagteam/` folder there. The `.gitkeep` files keep empty folders alive in git; leave them. If `.tagteam/` already exists, the project is set up; read its RULES.md instead.
2. Edit `.tagteam/RULES.md` to fit the project:
   - **Teams**: replace `A: <team>` with one line per team: a code in capital letters, then who it is (`A: sam's crew`, `QA: quinn's testers`). Ids are the code plus 4 digits (`A0001`), so every team needs a code before it files anything. The code is what keeps two teams from creating the same id; a long-lived branch that files its own tickets can have its own code too.
   - **Folders**: rename, add or remove folders to match how the project moves work. Each line says the folder's role (waiting, being worked, in review, finished, not committed to), so agents know where claims and reviews go. List waiting folders highest priority first; that order is their rank. Keep the list in sync with the folders on disk.
   - **Tags**: add the project's own tags; drop the ones it won't use. Keep `blocked`; the skill relies on it.
   - **Project rules**: write how this project reviews, tests and finishes work, in plain sentences (`UI changes need a screenshot`, `run npm test before commit`, `sam signs off on features`). Replace `none`.
3. Add one line to the project's agent instructions (`AGENTS.md`, `CLAUDE.md`): `Tickets live in .tagteam/; read .tagteam/RULES.md first.` That way agents without the skill installed still find the board.
4. Commit `.tagteam/`.

Anything RULES.md says overrides the tagteam skill's defaults.

## Distributed teams
Skip this if people share a directory, talk to each other, or have work handed out. It adds overhead that only pays off when separate clones keep picking up the same tickets.

- **Ownership in the files**: decide who takes what before work starts, and write it down: `assigned:` on the ticket, or a line per team or lane in RULES.md (`lane_ui belongs to team A`).
- **Automerge tagteam edits**: ticket moves shouldn't wait on a full CI run or a human review. Set up CI and review to skip the test suite and automerge a pull request when it only touches ticket files in `.tagteam/`. Keep `.tagteam/RULES.md` out of that: agents follow it, so a person should review changes to it.
