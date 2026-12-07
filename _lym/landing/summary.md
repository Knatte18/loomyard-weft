# Survey what a hub's life needs outside its closed area

The closed area's trial stopped at its first step, with a denied `~/.bashrc` and a failing `lym claude login`.
This change adds a study that walks a hub's whole life inside an area under `strace`,
so that every denial and every need outside the area is known before one design round and one combined fix.
It changes no production code: it adds a walk test, a table builder, the tables of two walks and the report.

The report is `docs/research/area-outside-needs-survey.md`, listed in `docs/research/README.md` with status `open`.

## What the report says

- It lists every denied access by step, with the right asked for, the process, the count in each walk and what it broke.
  Each row carries one choice: the area grants it, the supervisor does the work, or lym stops needing it.
- Three denials break something an operator sees: the shell's `~/.bashrc`, the lock beside the machine record, and ssh's files.
  The lock is the severe one.
  On a machine with no machine id, lym inside the area cannot write one, the prime is not claimed and no run starts.
- `lym claude login` fails the same way with the area off.
  The trace shows Claude's standard input and error on the pane's terminal and its standard output on a pipe.
  lym makes that pipe: on a terminal an operator verb's output is a summary writer, which the login verb hands to Claude.
- It lists the needs that were met, by step: programs, `/etc`, devices, the home's files, lym's state, sockets and network endpoints.
  It also lists every program the supervisor started outside the area.
- lym inside the area read `/proc/<pid>/cgroup` of every process on the machine, 3.28 and 2.70 million times in the two walks.
  That is four fifths of all traced calls.
- It closes with nine design questions for the operator.

## What was run

- Two walks inside an area, from one call of the walk test.
  Walk 1 ran every step.
  Walk 2 was cut off in its farm step: a file of the table builder was edited while it ran, and the test runner took the changed tree for a new call.
- That new call began a third walk, which was stopped by hand in its darn step.
  Its records are not in the tables.
- Before the walks, eight runs of the same steps with the area off, from four calls, debugged the rig.
  They are not walk data.
  The report uses one fact from them: the login step's outcome with the area off.
- The login step started the real `claude` binary and stopped at its first screen.
  No login was completed and no model turn ran.
- The Slack relay's requests went to a proxy of the test that records and refuses them, so no message reached Slack.

## Not observed

The report names these as not observed, with the cause:

- the darn run, its landing and its push inside the area, since the rig's fresh user has no machine id and the run never started;
- a writer's verbs in a session narrowed to its worktree, since no session narrowed;
- a completed Claude login, ssh with the user's own home and agent, the git credential helper, and Slack past the proxy.

No further walk was made to reach them: that was ruled new trial work, outside this study.
The report proposes the setup for it: one `lym beam start` and stop from a host shell before the area is turned on.

## Design decisions

- **The walk is a tier 3 test, run by hand only.**
  Under `strace` it runs for about 25 minutes, writes about 700 MB of trace under `.scratch/area-survey/`, and starts the real `claude`.
- **The trace is not committed; its tables are.**
  `docs/research/platform/area-outside-needs-survey/data` holds the tables of both walks, about 400 KB each.
- **The report sits at `docs/research/area-outside-needs-survey.md`.**
  Its walk test is in `internal/areacli`, since it needs that package's area rig.
  Its table builder and tables are in `docs/research/platform/area-outside-needs-survey/`.
- **The table builder now reads a call whose result strace padded.**
  strace 6.19 pads a short call such as `vfork()` so that its result starts at a fixed column.
  The builder skipped such lines, so a process started by `vfork` lost its parent and its domain.
  On walk 1 the fix took the lines it could not read from 4187 to 1, and the processes placed outside the area from 462 to 122.

## Merge danger

**Door:** two-way
**Blast radius:** docs
