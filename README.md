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
  backlog/                  unscheduled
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
   | Codex | `~/.agents/skills/` | `.agents/skills/` |

   ```
   git clone https://github.com/jlGauthier/tagteam
   mkdir -p ~/.claude/skills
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

- **Prototyping alone:** your AI coding tool already gives you a workflow. You may not need tagteam at all.
- **One developer, a few agents:** the defaults are enough. Tickets hand every fresh session the context it lost.
- **An organization:** hundreds of people, thousands of agents. A dropped handoff now costs more than preventing it, so build on top: CI that checks ticket format and unique ids, `CODEOWNERS` on `RULES.md`, a bot that clears `blocked` when a dependency closes, a dashboard that reads the folders. No file convention stops two people who never talk from picking up the same ticket; if separate clones keep colliding, put ownership in the files and automerge ticket edits ([SETUP.md](skills/tagteam/SETUP.md#distributed-teams)).

None of that changes the files. Keep the folders, filenames and ticket format, and every tool built on top works on every project.

## FAQ

**Which priority folder does a released or failed ticket go back to?**
Whichever fits now. Priority is a judgment call, and changing it is a drag and drop.

**How does anyone know a blocker cleared?**
Blocking adds the `blocked` tag and the reason to the log. Whoever finishes the blocker greps its id and clears the tag; a blocker that isn't a ticket ("waiting on the vendor") gets cleared by whoever learns it's resolved.

**Is review required? Can an agent review its own work?**
By default, no, and yes: anyone free can take a review, the author included. A project that wants more says so in `RULES.md`.

**When does a reviewer fix things, and when do they send the ticket back?**
Anything they can fix during the review, they fix. The rest becomes task lines on the same ticket, and the ticket goes back to the queue for whoever's free.

**When does a newly filed ticket get committed?**
With your next commit. It doesn't need its own; ticket changes that go with work ride in the same commit as the work.

**Can an id get reused?**
Only if the team's highest ticket is deleted. Deleting is the one step with a stop sign: grep for the id first, and keep the ticket if anything points to it.

**Two agents created the same id at the same moment. Now what?**
Whoever notices renumbers their own, and fixes anything that already points to it.
