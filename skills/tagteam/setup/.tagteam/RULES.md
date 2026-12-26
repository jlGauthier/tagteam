# Rules

## Teams
A: <team>

## Folders
- `p0/` waiting: drop everything
- `p1/` waiting: next
- `p2/` waiting: soon
- `p3/` waiting: committed, low
- `active/` being worked
- `review/` in review
- `done/` finished
- `backlog/` not committed to

## Tags
- `feature` `bug` `debt` `task`: kind of work
- `blocked`: can't move; reason in the log
- `p0`: urgent, for tickets in `active/` or `review/`
- `lane_<name>`: workstream

## Keep it small
- Group related small work into one ticket with a task list. A review that finds 12 nits adds 12 lines to the ticket it reviewed, not 12 tickets.
- Split out only the exceptions: the item that turns out hard, the item that's blocked. Give each its own ticket, link it from its line, and close the group when the rest is done.
- An epic is a ticket whose task lines are links.
- Small work, small overhead.

Why: every ticket is a file someone reads cold, with no memory of the last session. Twelve related lines in one file are one read with the whole picture; twelve files are twelve reads, and the thread connecting them is lost. Closing a ticket is cheap. Fragmentation is expensive. Structure that looks rigorous is often just overhead.

## Project rules
- none
