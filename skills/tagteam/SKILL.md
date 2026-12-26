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
- id: your team's code from RULES.md (capital letters), immediately followed by 4 digits. Stable; it's the shorthand for the work. The code keeps teams and branches from creating the same id. File under the team you work for; not listed → add your team to RULES.md first.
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
- `## Log` is optional. **Less is more.** Worth a line: created, blocked and why, review findings, handoff notes, a human's words. Not worth one: moves, claims, priority changes; the folder already says it.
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
- Split out: `split → <new id>` plus a few words, checked right away; it's no longer this ticket's work.
- Dropped: `dropped: why`, checked.
- Numbers never change and are never reused, so `A0014.3` always means the same line. Add new lines at the end.
- An epic is a ticket whose lines are plain links: `- [ ] 1. → A0020`, checked when A0020 finishes.
- All lines checked → the ticket can finish.

## Next id
Your team's highest number among the filenames in `.tagteam/`, compared as numbers, + 1. Match the code followed immediately by digits, so team `A` never counts `AB0007`. Write the file right away, then check that only one file carries that id; if two do, the later one takes the next number.

## Moves
| To | Do |
|---|---|
| File | next id, write it into a waiting folder (or not-committed-to), log `created`. |
| Reprioritize | move it between waiting folders. |
| Claim | move it to being-worked, `assigned:` you. |
| Release | move it back to a waiting folder, `assigned: -`, a log line if there's progress to pass on. |
| Hand off | change `assigned:`. A log line if there's something to pass on. |
| Block | add the `blocked` tag, reason in the log. Remove the tag when it clears. |
| Review | move it to in-review. |
| Kick back | move it back to being-worked, `assigned:` the worker, findings in the log. |
| Finish | move it to finished. Then grep its id: check its line in any epic, and clear `blocked` on tickets waiting on it, if it was their only blocker (check the log). |
| Reopen | move it from finished back to waiting or being-worked, reason in the log. |

## Deleting
Delete freely: finished, dead, duplicate. Git keeps everything. **Stop sign: `git grep --untracked -wE '<id>(_[a-z0-9-]+)?'` across the whole repo first** (tickets, code comments, docs, uncommitted files). If anything still references it, fix the reference or keep the ticket.

## Commit
When work is committed, its ticket changes go in the same commit. Stage only your own tickets; in a shared working directory others' moves are theirs to commit. Ticket changes with no work (filing, reprioritizing) go in whenever the project commits. Who commits, and when, follows the project's own rules. No ticket ids needed in commit messages: the diff links work to ticket, and `git log --follow` on a ticket file shows its history.

## Finding things
Swap in the folder names from RULES.md; drop the `--exclude-dir` flags for history:
- Board: list the folders.
- Mine: `grep -rlw 'assigned: ada' --exclude-dir=done --exclude-dir=backlog .tagteam/`
- Free work (waiting folders only): `grep -rl '^assigned: -' --exclude-dir=active --exclude-dir=review --exclude-dir=done --exclude-dir=backlog .tagteam/`, minus anything tagged `blocked`.
- Free reviews: `grep -rl '^assigned: -' .tagteam/review/`
- Blocked: `grep -rl 'tags:.*\bblocked\b' --exclude-dir=done --exclude-dir=backlog .tagteam/`
- Who references A0014: `git grep --untracked -lwE 'A0014(_[a-z0-9-]+)?'` (plain `-w A0014` misses filename links)
- Open tasks in a ticket: `grep -c -- '- \[ \]' <file>`

Gotchas:
- Check the hits: `-w 'assigned: ada'` also matches `ada-bot`.
- `.tagteam` is hidden: Claude Code's Grep searches it; plain `rg` needs `--hidden`.
- Don't end patterns with `$`: Windows checkouts end lines in `\r\n` and ripgrep's `$` misses them. Use `-w` or `\b`, but never `\b` right after `-`.
- A ticket's path changes on every move. Find it by id right before editing.
