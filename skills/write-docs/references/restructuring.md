# Restructuring a doc

Read when splitting, merging or moving docs.

1. Read it all and list its facts by heading. Two paths can point to the same file. Before merging apparent
   duplicates, compare their resolved paths and file identities so an edit through one cannot erase the other.
2. Give each fact its one home: README, a topic file, or the changelog for history.
3. Move, do not rewrite; keep the original wording of decisions.
4. Leave links where facts left, check every link (relative links inside moved text too), and commit as one change.

## Choosing a home

Start at the index readers already use. Give each project or area one entry with its purpose, responsible
role and README link. A folder that collects files needs admission and removal rules too. For example,
explain which exports belong there, who checks them and when they expire.

Put operating instructions with the project that runs the job. Link to generated inventories for schedules
and dependencies. Keep a maintained guide at a stable path. Give a one-time report or decision record a
dated filename, owner and status. Link the current rule to the reason and mark superseded records.

## Checking a move

Before editing, find incoming links to the old path and headings, including build scripts, agent instructions
and generated navigation. Update the generator where it owns a link. Preserve only material suitable for the
destination audience. Keep private evidence in its original location and summarise the decision for public readers.

Follow one route from the index to a specific answer, then try each incoming link. Report unresolved paths
and their owners. For recurring documentation checks, record a reason for each excluded item.
