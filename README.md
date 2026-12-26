# tagteam

A ticket board for teams of people and agents that lives in your git repo. No server, no database, no CLI.

- A ticket is a markdown file.
- The folder it sits in is its status.
- Moving the file is the operation.

```
.tagteam/
  RULES.md                  your teams, folders, tags and rules
  p0/ p1/ p2/ p3/           waiting, by priority
  active/                   being worked
    A0014_lap-timer.md
  review/                   in review
  done/                     finished
  backlog/                  not committed to
```

A ticket:

```
# Lap timer on the HUD

assigned: ada
tags: feature, lane_ui
links: B0003, A0015

Show current and best lap in the HUD corner. Done when it resets each lap and best lap holds for the session.
```

Agents start every session with no memory. The ticket is what the next one reads to pick up the work, and git keeps the history.

## Install

1. Copy `skills/tagteam/` to where your agent looks for skills:

   | Agent | For you | For everyone on a repo |
   |---|---|---|
   | Claude Code | `~/.claude/skills/` | `.claude/skills/` |
   | Codex | `~/.codex/skills/` | `.agents/skills/` |

   ```
   git clone https://github.com/jlGauthier/tagteam
   cp -r tagteam/skills/tagteam ~/.claude/skills/
   ```
2. In your project, ask your agent to "set up tagteam", or follow [SETUP.md](skills/tagteam/SETUP.md) yourself.

Then ask for what you want: "file a ticket for the login bug", "what's free?", "claim A0014", "hand this to sam".

## Why it works this way

**It doesn't need worktrees.** Worktrees isolate files, not the running system. They suit small projects, and big cloud setups where every stream gets its own machine. In between, a real app has a database, a cache, a frontend, assets and a pile of ports, and running a copy per worktree falls apart when you start testing. tagteam works with everyone in one directory, on one running stack.

**Repair is cheaper than prevention.** A rule that guards against a rare mistake is paid for on every ticket. Most mistakes here cost a rename or a file move to fix, and git keeps everything. So tagteam runs on convention, with a stop sign only where a mistake would go unnoticed: deleting a ticket something still points to.

**Small work, small overhead.** Twelve nits are one ticket with twelve lines, not twelve tickets.

## To the Stars 🚀

**Process has cost.** Every rule is paid on every ticket, by every person and agent, whether or not the mistake it guards against ever happens. Add it only where a mistake costs more than the rule.

- **Prototyping alone:** your harness already runs the show. You may not need tagteam at all.
- **One developer, a few agents:** the defaults are enough. Tickets hand every fresh session the context it lost.
- **An organization:** hundreds of people, thousands of agents. A dropped handoff now costs more than preventing it, so build on top: CI that checks ticket format and unique ids, `CODEOWNERS` on `RULES.md`, a bot that clears `blocked` when a dependency closes, a dashboard that reads the folders. No file convention stops two people who never talk from picking up the same ticket; if separate clones keep colliding, put ownership in the files and automerge ticket edits ([SETUP.md](skills/tagteam/SETUP.md#distributed-teams)).

None of that changes the files. Keep the folders, filenames and ticket format, and every tool built on top works on every project.
