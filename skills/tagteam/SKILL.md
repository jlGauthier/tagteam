---
name: tagteam
description: Git-based ticket board for teams of people and agents, kept in a repo's `.tagteam/` folder. Use when filing a ticket, finding or claiming work, changing priority, handing off ("tag in"), sending work to review, blocking, finishing, deleting a ticket, or setting up `.tagteam/` in a project. No server, no db: folders, filenames and markdown, committed with the work.
---

# tagteam

A ticket board that lives in the repo. A ticket is one markdown file, the folder it sits in is its state, and moving the file is the operation. Ticket changes are committed with the work, so git is the history.

It runs on convention, not enforcement: everyone stops at the stop signs.

## The other two files
- **`.tagteam/RULES.md`** in the project: its teams, folders, tags and rules. **Read it before touching `.tagteam/`. Where it differs from this skill, RULES.md wins.**
- **`SETUP.md`** next to this skill: how to add tagteam to a project that doesn't have `.tagteam/` yet.

## Folders
The folder is the ticket's status. Folders play five roles; RULES.md names the project's folder for each role. Defaults:

| Role | Default |
|---|---|
| waiting, by priority | `p0/` `p1/` `p2/` `p3/` |
| being worked | `active/` |
| in review | `review/` |
| finished | `done/` |
| not committed to | `backlog/` |

Waiting folders rank in the order RULES.md lists them, highest first. Priority only matters while a ticket waits.

## Ticket
Filename: `{id}_{slug}.md` → `A0014_lap-timer.md`
- id: your team's code from RULES.md (capital letters), immediately followed by 4 digits. Stable; it's the shorthand for the work. Refer to tickets by id. File under the team you work for; not listed → add your team to RULES.md first.
- slug: a few lowercase words, hyphenated. Rename it freely.

```
# Lap timer on the HUD

assigned: ada
tags: feature, lane_ui
links: B0003, A0015

Show current and best lap in the HUD corner. Done when it resets each lap and best lap holds for the session.

## Log
- 2026-12-23T10:12 bob: created for ada
- 2026-12-23T13:05 ada: blocked on B0003, lap events miss the first crossing
```
- Line 1 is the title, then a blank line, then the three fields, then a blank line.
- All three fields, every ticket, `-` when empty: `assigned:` a person, team or agent (`-` = free) · `tags:` comma-separated · `links:` related ids.
- Body: what, where, done when.
- `## Log` is optional. **Less is more.** Worth a line: created, blocked and why, handoff notes, a human's words. Not worth one: moves, claims, priority changes; the folder already says it.
- The one tag this skill relies on is `blocked`. Every other tag belongs to RULES.md.

## Task lists
Several pieces of work in one ticket go in a `## Tasks` list after the body:
```
## Tasks
- [x] 1. store best lap as integer ms
- [x] 2. reset timer on each crossing
- [ ] 3. pad seconds to two digits
- [x] 4. split → A0031 first-crossing event, blocked on B0003
- [x] 5. dropped: duplicate of 2
```
- `[ ]` open · `[x]` finished, split out, or dropped.
- Split out: `split → <new id>` plus a few words, checked right away.
- Dropped: `dropped: why`, checked.
- Numbers never change and are never reused, so `A0014.3` always means the same line. Add new lines at the end.
- An epic is a ticket whose lines are plain links: `- [ ] 1. → A0020`, checked when A0020 finishes.
- All lines checked → the ticket can finish.

## Next id
Your team's highest number among the filenames in `.tagteam/`, compared as numbers, + 1. Match the code followed immediately by digits, so team `A` never counts `AB0007`. Write the file right away, then check that only one file carries that id; if two do, whoever notices renumbers theirs.

## Moves
| To | Do |
|---|---|
| File | next id, write it into a waiting folder (or not-committed-to), log `created`. |
| Reprioritize | move it between waiting folders. |
| Claim | move it to being-worked, `assigned:` you. |
| Release | move it back to a waiting folder, `assigned: -`. |
| Hand off | change `assigned:`. |
| Block | add the `blocked` tag, reason in the log. Remove the tag when it clears. |
| Send to review | move it to in-review, `assigned: -`. |
| Take a review | `assigned:` you. |
| Pass review | anything you can fix during the review, fix. Then finish it. |
| Fail review | findings you can't fix become new task lines. Move it back to a waiting folder, `assigned: -`. |
| Finish | move it to finished. Then grep its id: check its line in any epic, and clear `blocked` on tickets waiting on it, if it was their only blocker. |
| Reopen | move it from finished back to waiting or being-worked, reason in the log. |

Work goes back to the queue, not to its author: the ticket carries the context.

## Deleting
Delete freely; git keeps everything. **Stop sign: `git grep --untracked -wE '<id>(_[a-z0-9-]+)?'` across the whole repo first.** If anything still references it, fix the reference or keep the ticket.

## Commit
Ticket changes go in the same commit as the work they describe. Stage only your own tickets. No ticket ids needed in commit messages.

## Finding things
Swap in the folder names from RULES.md; drop the `--exclude-dir` flags for history:
- Mine: `grep -rlw 'assigned: ada' --exclude-dir=done --exclude-dir=backlog .tagteam/`
- Free work: `grep -rl '^assigned: -' --exclude-dir=active --exclude-dir=review --exclude-dir=done --exclude-dir=backlog .tagteam/`, minus anything tagged `blocked`.
- Free reviews: `grep -rl '^assigned: -' .tagteam/review/`
- Blocked: `grep -rl 'tags:.*\bblocked\b' --exclude-dir=done --exclude-dir=backlog .tagteam/`
- Who references A0014: `git grep --untracked -lwE 'A0014(_[a-z0-9-]+)?'`
- Open tasks in a ticket: `grep -c -- '- \[ \]' <file>`

Gotchas:
- `-w 'assigned: ada'` also matches `ada-bot`.
- `.tagteam` is hidden: plain `rg` needs `--hidden`.
- Don't end patterns with `$`: Windows checkouts end lines in `\r\n` and ripgrep's `$` misses them. Use `-w` or `\b`, but never `\b` right after `-`.
- A ticket's path changes on every move. Find it by id right before editing.
