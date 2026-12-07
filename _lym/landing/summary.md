# Survey what a hub's life needs outside its closed area

The closed area's trial stopped at its first step, with a denied `~/.bashrc` and a failing `lym claude login`.
This change adds a study that walks a hub's life inside an area under `strace`,
so that the denials and outside needs can be settled in one design round and one combined fix.
It changes no production code: it adds a walk test, a table builder, the tables of two walks and the report,
and it fixes one farm test.

The report is `docs/research/area-outside-needs-survey.md`, listed in `docs/research/README.md` with status `open`.

## What the report says

- It lists the denied accesses by step, with the right asked for, the process, the count in each walk,
  what each broke and a recommendation.
- Three denials break something an operator sees: the shell's `~/.bashrc`, the lock beside the machine record,
  and ssh's `known_hosts`, which the report traces to the test rig's own home.
  The lock is the severe one:
  on a machine with no machine id, lym inside the area cannot write one, the prime is not claimed and no run starts.
- `lym claude login` fails the same way with the area off.
  On a terminal, an operator verb's output is a summary writer, which the login verb hands to Claude.
  Claude's standard output is then a pipe, and it takes that for print mode.
- It lists the needs that were met without a denial, and the programs the supervisor started outside the area.
- lym inside the area opened `/proc/<pid>/cgroup` files 3.28 and 2.70 million times in the two walks,
  four fifths of all traced calls.
- It closes with the design questions for the operator.

## Design decisions

- **The walk test runs by hand only.**
  `TestAreaSurveyWalk` in `internal/areacli` runs under `strace`, takes many minutes,
  leaves about 700 MB of trace per walk under `.scratch/area-survey/` and starts the real `claude`.
- **The trace is not committed; its tables are**, under `docs/research/platform/area-outside-needs-survey/data`.
- **The walk test imports the table builder's package** from `docs/research/platform/area-outside-needs-survey/areatrace`.
- **No real login and no Slack message.**
  No login was completed and no model turn ran.
  The Slack relay's requests go to a proxy of the test, which records and refuses them.
- **A farm test in `internal/gatecli` now releases its lease.**
  Its helper left the farm's slot held after a run, so `TestFarmFlowsOnOneLiveFarm` timed out waiting for an idle farm.
  No assertion changed.

## To check by hand

- **A third, partial walk ran, although the study was limited to two.**
  It began when a file was edited during walk 2, which also cut walk 2 off in its farm step,
  and it was stopped by hand in its darn step.
  `docs/research/area-outside-needs-survey.md`, under "The runs", says so, and the tables hold none of its records.
- **The walk's ssh command changed after the walks and no walk has run it since.**
  A new walk will not reproduce the report's rows for ssh's files under the password database's home.
- **The report's wording on Claude's "first screen" or "login screen" does not match its step table**,
  where `claude-login` ended with the print-mode error in both walks.
- `newSurveyWalk` in `internal/areacli/survey_linux_test.go` still writes `$HOME/.ssh/config`,
  which the walk's ssh command no longer reads.
- **Not observed inside the area:** the darn run, its landing and its push, since the run never started,
  and a writer's verbs in a narrowed session.
  Also not observed: a completed Claude login, ssh with the user's own home and agent, the git credential helper,
  and Slack past the proxy.
  Walk 2 did not finish its farm call or reach the stop step.
  The report proposes a setup for reaching the darn run:
  one `lym beam start` and stop from a host shell before the area is turned on.

## Merge danger

**Door:** two-way
**Blast radius:** tests
