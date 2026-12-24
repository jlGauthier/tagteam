# Setting up tagteam in a project

1. If the repo root has no `.tagteam/` yet, copy this skill's `setup/.tagteam/` folder there. The `.gitkeep` files keep empty folders alive in git; leave them. If `.tagteam/` already exists, the project is set up; read its RULES.md instead.
2. Edit `.tagteam/RULES.md` to fit the project:
   - **Teams**: replace `A: <team>` with one line per team: a code in capital letters, then who it is (`A: sam's crew`, `QA: quinn's testers`). Ids are the code plus 4 digits (`A0001`), so every team needs a code before it files anything.
   - **Folders**: rename, add or remove folders to match how the project moves work. Each line says the folder's role (waiting, being worked, in review, finished, not committed to), so agents know where claims and reviews go. List waiting folders highest priority first; that order is their rank. Keep the list in sync with the folders on disk.
   - **Tags**: add the project's own tags; drop the ones it won't use. Keep `blocked`; the skill relies on it.
   - **Project rules**: write how this project reviews, tests and finishes work, in plain sentences (`UI changes need a screenshot`, `run npm test before commit`, `sam signs off on features`). Replace `none`.
3. Commit `.tagteam/`.

Anything RULES.md says overrides the tagteam skill's defaults.
