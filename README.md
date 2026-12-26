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

1. Copy the skill to where your agent looks for skills. For Claude Code:
   ```
   git clone https://github.com/jlGauthier/tagteam
   mkdir -p ~/.claude/skills
   cp -r tagteam/skills/tagteam ~/.claude/skills/
   ```
   To share it with everyone on a repo, copy it to that repo's `.claude/skills/` instead.
2. In your project, ask your agent to "set up tagteam", or follow [SETUP.md](skills/tagteam/SETUP.md) yourself.

Then ask for what you want: "file a ticket for the login bug", "what's free?", "claim A0014", "hand this to sam".

## Why it works this way

**It doesn't need worktrees.** Worktrees isolate files, not the running system. They suit small projects, and big cloud setups where every stream gets its own machine. In between, a real app has a database, a cache, a frontend, assets and a pile of ports, and running a copy per worktree falls apart when you start testing. tagteam works with everyone in one directory, on one running stack.

**Repair is cheaper than prevention.** A rule that guards against a rare mistake is paid for on every ticket. Most mistakes here cost a rename or a file move to fix, and git keeps everything. So tagteam runs on convention, with a stop sign only where a mistake would go unnoticed: deleting a ticket something still points to.

**Distributed coordination isn't free.** No file convention stops two people who never talk from picking up the same ticket. Most teams don't need to solve that, so tagteam doesn't charge everyone for it. If yours does, use ownership in the files, and let CI and review automerge tagteam edits. See [SETUP.md](skills/tagteam/SETUP.md#distributed-teams).

**Small work, small overhead.** Twelve nits are one ticket with twelve lines, not twelve tickets.
