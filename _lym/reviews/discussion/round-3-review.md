---
verdict: BLOCKING
findings:
  - id: F4
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md#D9
    summary: "D9 has part 4 rewrite the study's outcome to say the git-lookup recommendation is left to git-lookups-in-process, but that run has already committed an outcome item recording it as acted on, so the rewrite would replace a true item with a false one and drop its slug"
    fix: "In D9 replace the sentences from 'Parts 2 and 3 each extend that outcome' through 'batten-fabric-test-restructure`.' with: 'Parts 2 and 3 each extend that outcome, in the preamble and the index entry, with the packages they moved. Part 4 keeps `status: open` and records that the template recommendation was acted on in all seven packages, with second clones still built per test. Every part edits only its own items of the outcome, keeps every item another change wrote, and names each of its items with the landing part's slug. The outcome names the `internal/battencli` and `internal/fabriccli` restructure as open and left to `batten-fabric-test-restructure`. It keeps the item `git-lookups-in-process` wrote for the git-lookup recommendation, and names that recommendation as left to it only while no such item stands.' Apply the same keep-other-items rule to the part 1 sentence. In the second D9 Review criterion replace 'name this task for the template recommendation and name `git-lookups-in-process` and `batten-fabric-test-restructure` for the other two' with 'name the part slugs for the template recommendation, name `batten-fabric-test-restructure` for the restructure, and keep any item `git-lookups-in-process` wrote, naming it for the git lookups either way; after every part, no item another change wrote is removed or reworded'."
  - id: F5
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md#Acceptance criteria
    summary: "The D2 criterion's 'the after figure is no higher' and the D7 bar 'sleep_seconds does not rise' compare one run with one run of figures that differ between two runs of the same tree, so a correct change fails them by chance"
    fix: "Replace the D2 `internal/battencli` criterion bullet with: '- D2 Review: the copy path of a two-origin template in `internal/hubforge/template.go` starts the same git commands as before the change; any command the one-repository base needs sits on a branch only a one-repository template takes.' In D7 replace 'and `sleep_seconds` does not rise' with 'and `sleep_seconds` rises by no more than the gate's own sampling allowance, `gateslot.SleepSlack` of the before figure, which is 3 times the square root of the before figure plus 1'. The D7 criterion then needs no other change, since it asks for the figures and for each package to meet its target."
  - id: F3
    carries: F3
    severity: LOW
    class: design
    location: _lym/discussion/decision-record.md#D7
    summary: "D7's census step counts every fixture git process of a test, direct-exec commits and pushes included, not the git of the hub the test still builds, so the missed-target allowance credits git that no template would remove and no target counted"
    fix: "In D7's paragraph on a package that misses its target, replace 'counting the fixture git processes whose place is that test as the study's Method counts them' with 'counting the fixture git processes whose place is that test and whose root process starts git by an absolute path or with `-c core.hooksPath`, the study's per-test builds through production verbs, so a bare `git` direct exec and its children are left out'. In the D7 criterion replace 'each test's fixture git count from that census run' with 'each test's production-verb fixture git count from that census run'."
prior:
  - id: F1
    status: resolved
    answer: "D9, D6 item 4, the D9 Review criteria and Q7 all keep status open after part 4. The new wording about git-lookups-in-process is a separate defect, F4."
  - id: F2
    status: resolved
    answer: "D7 and both criteria name --host local, and D7 reads with --slug, which report.go applies before it picks the newest record, and checks host and measured time."
  - id: F3
    status: open
    answer: "The named census step runs and gives per-test figures, but they count more than the hub builds the allowance is about; carried at LOW."
---

### [BLOCKING] Part 4 would overwrite the git-lookup outcome another run has written

**Location:** `_lym/discussion/decision-record.md#D9`, with the second D9 Review criterion.

**Issue:** Commit `502e78fd4` on branch `git-lookups-in-process` sets the study's preamble and index outcome to
say the lookup recommendation "was acted on by `git-lookups-in-process`".
The commit is not on `main` yet, and its task is running.
It lands ahead of part 4 unless that run stalls through three parts.
D9 has part 4 "rewrite" the outcome to say that recommendation "is left to `git-lookups-in-process`",
and the D9 Review criterion passes on that wording.
`PATTERN-research-preamble` has the outcome list what was done because of the study, each item with its slug or commit,
so this design breaks a listed constraint.
The round-2 fix brought the sentence in.

### [BLOCKING] Two criteria fail on unchanged code by run-to-run variance

**Location:** `_lym/discussion/decision-record.md#Acceptance criteria`, the D2 `internal/battencli` bullet,
and the D7 bullet through D7's `sleep_seconds` bar.

**Issue:** I ran `lym gate test --tier 2 --host local --no-carry` twice over one unchanged tree
(run records `20261218T074413Z-tier2-3310843.json` and `20261218T074645Z-tier2-3496998.json`):

| package | `git_calls`, run 1 and run 2 | `sleep_seconds`, run 1 and run 2 |
|---|---|---|
| `internal/battencli` | 13201, 13198 | 0, 0 |
| `internal/beamcli` | 4741, 4741 | 3, 3 |
| `internal/fabriccli` | 6056, 6059 | 7, 8 |
| `internal/pairteardown` | 6643, 6634 | 0, 1 |

With run 2 as the before figure, `internal/battencli` fails "no higher" although nothing changed.
With run 1 as the before figure, `internal/fabriccli` and `internal/pairteardown` fail "does not rise".
The hub's earlier run records show `sleep_seconds` from 1 to 3 for `internal/beamcli`,
7 to 9 for `internal/fabriccli` and 0 to 2 for `internal/pairteardown`.
`sleep_seconds` is sampled once a second, and the gate's own ratchet allows for it with `gateslot.SleepSlack`.
A failed criterion here would send a correct part back, or to repeated runs until a figure happens to fall.

### [LOW] The missed-target allowance counts more than the hubs still built per test

**Location:** `_lym/discussion/decision-record.md#D7`, the paragraph on a package that misses its target.

**Issue:** The target is derived from the study's per-test pair-build column, which leaves direct execs out.
The census step counts all fixture git of a test.
My census run of `internal/landingshed` shows 16 to 36 direct-exec processes in each heavy test.
The study counts 1,063 direct execs in `internal/fabriccli`, whose target is 500, and 1,466 in `internal/boardengine`.
The half-target floor still bounds the miss.

## Focus verdicts

- Study status: D9, D6 item 4, the D9 Review criteria and Q7 agree with each other, and `status: open` is right.
  The outcome does not read true after part 4 (F4).
  The same rewrite calls the template recommendation acted on without saying that its second-clone half was declined by D3;
  F4's fix covers it.
- Measured figures: each read requires this machine's `host` and a `measured` time inside the part's own call,
  and `--slug` filters records before the newest is picked (`internal/gatecli/report.go`, `runReport`).
  Both runs therefore stand on one host and are the part's own.
  The figures themselves vary between runs of one tree (F5).
- Missed target: the census command works under `lym gate test`.
  I ran it on `internal/landingshed`; it exited 0 and wrote a census that splits by test.
  Explicit targets plan no guard step, so no other test binary overwrites the file.
  What it counts is wider than the allowance means (F3).

## Rejected

- D7's targets against `git-lookups-in-process`: not raised, since the target figures are not on a changed hunk.
  That run's tier 2 records read `internal/fabricengine` at 11,198 and `internal/battencli` at 11,887,
  against baselines of 13,161 and 13,199.
  The absolute targets come from the study's columns before that cut, so each is a larger share of what is left.
  By my estimate from the study's figures they stay below the reduced ceiling.
  The parent may want them restated before filing the parts.
- The census command's `<file>` as a relative path, which would land in the package directory: the implementer picks the path.
