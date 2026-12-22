---
format: 5
approved: true
language: go
---

# Plan: cut the landing and fabric packages' tests to core rows and broad flows

Cut the test code of `internal/landingshed`, `internal/fabriccore`, `internal/fabricengine`, `internal/fabriccli`, `internal/pairteardown` and `internal/gitrepo` the way the fabric engine's was cut.
Rules that tests now prove through git, a hub or a hand-written stand-in move into pure functions with tier0 rows: Finalize's into the new leaf `internal/landingcore`,
fabric verbs' into `internal/fabriccore`, and `pairteardown`'s and `gitrepo`'s into pure functions of their own packages.
Each of `landingshed`, `pairteardown`, `fabriccli` and `gitrepo` gets one rig and a few tier1 flows, and one cut card per package deletes what the rows and flows cover, by the redundancy report.
No verb's behaviour changes.
Card 1 records the before figures and card 24 the after figures in `docs/benchmarks/test-cut-landing-fabric.md`, a measurement report committed on the code branch,
so the `Describe` writer reads it in the task branch's diff and copies the figures and the redundancy lines into the change description (D8, D9).

## Card Index

1 — measure-before — record each package's before test lines, top-level tests and tier1 git calls
2 — landingcore-finalize-steps — create internal/landingcore and move Finalize's step choices into it
3 — landingcore-queue-choices — move the landing queue's inline choices into the core
4 — landingcore-gate-fixer-choices — move the gate and fixer choices into the core
5 — landingcore-owner-preverify — move the owner, recheck, pre-verify and hand-off choices into the core
6 — landingcore-prreview-choices — move PR review's wait, session and landing choices into the core
7 — landingcore-guard-premerge-align — move the parent guard, pre-merge and ahead-align choices into the core
8 — landingshed-rig-flow — add landingshed's rig and its local-landing flow
9 — fabriccore-fold — fold fabriccore's lone error-path tests into their tables
10 — fabriccore-destroy-ownership — move the destroy gate's ownership checks into fabriccore
11 — fabriccore-host-git-rules — move the host git, records, Bolt and routing rules into fabriccore
12 — fabriccore-engine-misc-rules — move fabricengine's rescue, config, leftover, archive and pair-complete rules into fabriccore and lower its builder cap
13 — fabriccore-anchor-remove-rules — move fabriccli's anchor change and remove rules into fabriccore
14 — fabriccli-rig-flows — add fabriccli's rig, its pair-life flow and the anchor flow's steps
15 — pairteardown-rules — move Teardown's choices into pure functions with table rows
16 — pairteardown-rig-flow — add pairteardown's rig and its ended-pair flow
17 — gitrepo-rules — move gitrepo's push destination and tracking ref choices into pure functions and give the push error classifiers rows
18 — gitrepo-rig-flows — add gitrepo's rig and its five family flows
19 — redundancy-reports — run the six redundancy reports one at a time and record their lines
20 — landingshed-cut — cut landingshed's narrow tests and cap its builder calls
21 — pairteardown-cut — cut pairteardown's narrow tests and cap its builder calls
22 — fabriccli-cut — cut fabriccli's narrow tests, cap its builder calls and update the inventory's preamble
23 — gitrepo-cut — cut gitrepo's per-operation tests, put its builders on the rig and cap its builder calls
24 — measure-after — record each package's after figures
25 — landingshed-second-cut — cut landingshed's remaining tests a row or flow step can hold, by the amending entry's rules
26 — pairteardown-second-cut — cut pairteardown's remaining tests a row or flow step can hold, by the amending entry's rules
27 — fabriccli-second-cut — cut fabriccli's remaining tests a row or flow step can hold, by the amending entry's rules
28 — gitrepo-second-cut — cut gitrepo's remaining tests a row or flow step can hold, by the amending entry's rules
29 — measure-after-second-cut — measure the after figures again and state the test lines against the before total

## Shared Decisions

### Decision: card order

- **Decision:** Card 1 measures before any card edits a test of the six packages (D8).
  `landingcore` and `landingshed`'s moves come first (cards 2 to 8), then the other packages (cards 9 to 18), each package's rule moves before its rig and flows.
  Card 19 runs the redundancy reports after every row and flow exists and before the cut cards 20 to 23; card 24 measures after them.
  The cut cards run in a chain only because each edits the figures file; they touch disjoint packages.
- **Rationale:** the decision record's notes for the plan writer and D9.
- **Applies to:** all cards

### Decision: staged facts for every moved rule

- **Decision:** A moved rule is a function from plain facts in its home's own types to a choice, a refusal with its way forward or a step; it never takes a type of a package that reads the hub.
  Where a choice turns on reads made one after another, the facts carry each read made so far and the function answers which read is due next,
  so the caller reads no more than before and in the same order (D2, `PATTERN-fabric-core`).
  The caller keeps every read, seam call, write, lock and sleep, keeps its own signature, and asks the function at each choice.
  A refusal or way forward that moves keeps its words, character for character; a row asserts the kind, the step and the verb a way forward names, not the whole text (D2, D7).
  Expected values are literals.
  A moved rule declares no name another package owns: where its home cannot import the declaring package, the name is a field of its facts,
  which the caller fills from the declaring constant or helper, and a row hands its own literal in.
  In `landingcore` that covers names such as halt kind names (`string(HaltX)`), reason prefixes (`LandingStopPrefix`, `OwnerHaltPrefix`), the producer name and resume step (`gotoResumeStep`),
  config and beam key names (`keyName`, `gateKeyName`, `beamPullRequestName`), the `beamsetting` keys and mode values, `configengine.AbsentValue`,
  a declared error's text such as `ErrNoFixReviewHalt`'s, and a path list rendered under a cap (`dirtyPathList`).
  The root's adopt subject, which `ownerHaltReason` writes as the literal `"root"`, stays that literal in `landingshed`, handed in as a fact, so `landingshed` gains no import for it.
- **Rationale:** D2, D3 and `PATTERN-loom-core`'s model.
- **Applies to:** cards 2 to 7, 10 to 13, 15 and 17

### Decision: no Deps or verb change

- **Decision:** No card changes a field of `landingshed.Deps`, an exported signature, or a verb's inputs, outputs, refusals or words, so `envkit.LandingDeps` keeps building and no caller outside a moved rule's package changes.
- **Rationale:** the record's scope (Out) and its `envkit.LandingDeps` constraint.
- **Applies to:** cards 2 to 7, 10 to 13, 15 and 17

### Decision: stand-ins

- **Decision:** No new test uses a standing fake or a stand-in kept for its tests (D4).
  The flows' `Deps` hold no stand-in: `landingshed`'s flow fills each seam with a production value or leaves it nil as D6 lists, and its `Shuttle` is `shuttleengine.Runner` over `tmuxrec.IdleSession`, a seam no test drives.
  The cut cards delete each stand-in D4 removes that no kept test builds on, keep the standing fakes D4 names for their existing tests, and update the inventory rows as D11 sets:
  done for a removed stand-in, kept only for named tests for a removed stand-in a kept test builds on, unchanged and naming its tests for a kept standing fake.
- **Rationale:** D4, D6, D11 and `PATTERN-test-stand-ins`.
- **Applies to:** cards 8, 14, 16, 18 and 20 to 22

### Decision: deletion by the redundancy report

- **Decision:** Every redundancy run is `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./<package> -out .scratch/test-redundancy-test-cut-landing-fabric-<package base name>.md`,
  with `tier2` added for `internal/pairteardown` alone, one run and one file per package, one at a time (D9).
  Card 19 runs them and quotes each `redundancy: <pkg> (<n> tests)` line; a cut card deletes only what a kept row or flow covers, only the report's removable set together,
  and keeps every test whose rule no row or flow holds yet (D7).
  Each package's report runs once, in card 19; no cut card runs it again (D9).
  `fabriccore` and `fabricengine` get the report for the figures alone: `fabriccore`'s cut is card 9's fold, and no `fabricengine` flow is cut (D1).
- **Rationale:** D7 and D9.
- **Applies to:** cards 19 to 23

### Decision: baselines and test counts

- **Decision:** The first card that raises a package's count of top-level tests and subtest calls raises its baseline with `lym gate baseline raise github.com/Knatte18/loomyard/internal/<package> --reason <why>` naming the new tests (D8):
  every raise names the package by its import path, since the verb refuses a directory path.
  Card 2 raises `internal/landingcore`; card 8 `landingshed`; card 14 `fabriccli`; card 15 `pairteardown`; card 17 `gitrepo`;
  and for `fabriccore` the first of cards 10 to 13 whose tests and subtest calls pass its merge-base count after card 9's fold.
  Each raise is named with its reason in the figures file's `## Baseline rises`.
  A package past its cost baseline at card 24 is raised and named the same way.
- **Rationale:** D8 and `PATTERN-test-speed`'s test-count rule.
- **Applies to:** cards 2, 8, 10 to 17 and 24

### Decision: the file-length ratchet

- **Decision:** `internal/landingshed/finalize.go` stands on `cmd/lym#fileLengthRatchet`; each card that shrinks it lowers its entry to the new length, or removes it once the file is at 1000 lines or fewer, in the same card.
  No card changes `internal/fabricengine/destroy.go` or `internal/fabricengine/pushclassified.go`.
- **Rationale:** the record's `PATTERN-file-length` constraint.
- **Applies to:** cards 2, 4, 5 and 20

### Decision: the push tracking writes of 7fb00112a

- **Decision:** `7fb00112a` reaches this branch only when Finalize merges the parent, so card 17 reads the files it touches as that commit left them and moves only the choices that version still decides inline,
  keeping the in-process tracking-ref and upstream writes and their fallbacks out of the move.
  The push tests it changed are not folded, since the commit reaches the branch only after the cut cards; the builders they call move onto the rig,
  and `newBareRemote`, `newRepoWithRemote` and `cloneFromBare`, which `TestPush` and `TestOwnBranchPlumbing` call, keep their old names as bindings.
- **Rationale:** the record's added entry on D3's push-destination moves.
- **Applies to:** cards 17, 18 and 23

### Decision: the tier0 budget

- **Decision:** The plan's new and widened tier0 tests add under 4 seconds to one tier0 run, well within the plan tier0 budget of 60 seconds:
  cards 2 to 7 about 1.8 seconds, cards 9 to 13 about 0.5, card 15 0.1, card 17 0.1 and the four builder caps of cards 20 to 23 about 1.2.
- **Rationale:** the hub's plan tier0 budget.
- **Applies to:** cards 2 to 7, 9 to 13, 15, 17 and 20 to 23
