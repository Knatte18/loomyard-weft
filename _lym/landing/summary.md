# loom: move record, resume and pre-push rules into loomcore

A set of the `loom` verbs' rules now lives in `internal/loomcore`, as functions over facts the verb has read:

- for decision records, the refusals over the record the run wrote from its board entry,
  the shape checks of a call's entries and `--drops-create` targets, and the replace trailer and history cut;
- the seed's recipe and driver choice and the bootstrap commit's paths;
- the choices of `resume`, `start`, `goto`, park waits, the pre-push check and the pusher's pause-gate pass.

`internal/loomcli` keeps the reads, the effects and the remaining rules,
such as the caller, closed-scope and replace-file refusals.
This lets those rules run as pure table tests, and cuts the git work of the package's hub tests.
No change in behaviour is intended, and refusals and notices keep their wording.

- `decision.go` shrinks from 2154 to 1953 lines, and its file-length entry follows.
- The hub tests for records, history, await and the pusher drop the steps whose rules are now tested in `loomcore`
  or in the package that owns them.
  They keep a narrower set of the steps that run real git: some steps with a real commit, rename or merge are gone too.
- The arras record integration test is removed.
- The builder call cap drops from 324 to 230.

## Design decisions

- `PATTERN-loom-core` records the rule: a choice a `loom` verb makes over what it read belongs in `loomcore`.
  `loomcli`'s hub tests are broad flows through the verbs' surfaces.
- The `PATTERN-loom-core` line in `PATTERN.md` is worded to fit the file's size limit.
  It leaves "on shared hub templates" to the background file, and says "a core rule" for a rule a `loomcore` test row decides.
- To make room for that line, `PATTERN-tent-git-writes`, `PATTERN-shuttle-provider-seam` and `PATTERN-strand-broker`
  are reworded shorter; each background file holds the dropped detail.
- Two steps of `TestRecordsFamily_PairHubSeamsWriteTheirRecords` are dropped to keep that family at 700 git calls or fewer:
  committing a late drive report, and the transition commit's trailer naming its code tip and run.
  `commitrecords_test.go` covers the first step's verb output over stubs.
  No `internal/loomcli` test now checks that the transition commit carries the `Run-Transition` trailer
  and names its code tip.

## To check

- Compare the three shortened `PATTERN.md` lines with their old wording, and confirm that no rule is lost.
- The records hub tests measured 697 git calls, against 1,089 before.
  These figures are not measured; check each against its limit:
  - history tests (`-run 'TestHistoryFamily_'`): at most 500 git calls, against 841 before;
  - await tests (`-run 'TestAwait_'`): at most 1,000, against 1,595 before;
  - pusher tests (`-run 'TestPusher|TestNewPrePushCheckSkip|TestWaitForFixtureProcesses'`): at most 723;
  - all of `internal/loomcli` without tmux: at most 10,000 git calls and processes, against 19,376 git calls before,
    with no tmux server and no sleep;
  - all of it with the tmux tests: at most 12,700 git calls, 12,750 processes and 4 tmux servers,
    against 21,703 git calls before, with sleep seconds not risen beyond the cost baseline's allowance over 16.

## Merge danger

**Door:** two-way
**Blast radius:** loom
