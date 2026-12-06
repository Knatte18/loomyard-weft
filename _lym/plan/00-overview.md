---
format: 5
approved: false
language: go
---

# Plan: autonomy module core — dispatch, run-post reroute, mail to the orch and reply relay

Build the autonomy module, `internal/autonomyengine`, that every dobby runs once a tick (D1).
It signs as a creel program per dobby (D2).
A run's posts to an orch parent go to the module of the run's own dobby while that module is live and fresh, and fall back to the orch through creel when it is not (D3).
The module mails the orch one `[autonomy]` line naming a file holding its instruction and the quoted original, and relays the orch's reply to the asker (D4).
At `off`, every line reaches the orch as today.

## Card Index

1 — autonomy-route-row — add the autonomy-route row to the settlement table and the overview's rendering
2 — autonomy-tick-record — create autonomyengine with its sender, paths, StaleAfter and tick record
3 — creel-program-held-questions — count a rerouted question a program holds as open, carry PostTags.Fallback, add the program settle-unanswered verb
4 — creel-fallback-sweep — add the hold-mark verb and the sweep that moves an untended rerouted post to its fallback orch
5 — orchroute-run-post-rule — add RunPostReceiver, the one reroute rule for a run's post
6 — run-post-reroute-callers — apply the rule on orchcli's notice paths and creel's --parent post, and tag every run notice with its run
7 — autonomy-forward-file — write the forward file from per-kind and per-verdict stencils with the original quoted under it
8 — dobby-question-chase-id — let the module read the question id of a question stall's chase line
9 — autonomy-module — the module's Hand, Tick, mailbox, relay record and settles
10 — dobby-autonomy-wiring — run the module in every dobby and hand it each of the dobby's lines to the orch

## Shared Decisions

### Decision: where StaleAfter and the tick record sit

- **Decision:** they sit in `internal/autonomyengine` itself (card 2).
  The package never imports `internal/creelcli`, `internal/orchroute` or `internal/orchcli`.
  Its creel calls go through its `Creel` interface and its orch resolution through a `Deps` seam, both wired in `internal/beamcli` (card 10).
- **Rationale:** the record's plan note asks the plan to fix this seat.
  `orchroute` imports `hubgeom`, which imports `dobbyengine`, and `creelcli` imports `orchroute`.
  `go list -deps` shows that none of `dobbyengine`, `creelengine`, `hubevents`, `stencilstore`, `state`, `lymdirs`, `agentname`, `stopclass` or `hubgeom` reaches `orchroute`, `creelcli` or `orchcli`.
  So `orchroute` (card 5) and `creelcli`'s daemon wiring (card 4) can import `autonomyengine` with no cycle.
  `creelengine` itself never imports it: `creelcli` hands `StaleAfter` to the daemon as `Options.FallbackAfter`.
- **Applies to:** cards 2, 4, 5, 9, 10

### Decision: the tick record stands for "the module's program has read"

- **Decision:** `orchroute`'s rule (card 5) reads the program's first read from the tick record, not from creel.
  The module writes the tick record only after a mailbox read that succeeded (card 9).
- **Rationale:** creel journals a program's first read, so a program that has read once stays a receiver (`internal/creelengine/fold.go`, `pool.applyRead`).
  A fresh record therefore implies the receiver exists.
  `orchroute` would otherwise need a creel client, which only `creelcli` builds.
- **Applies to:** cards 5, 9

### Decision: what the module does with an item

- **Decision:** `autonomy-route` decides whether the module takes an item at all.
  At `none`, the `off` column, a dobby line goes through its seam's own post as today.
  At `lym`, the module asks `stopclass.Decide` for the row `rowOf` maps the item's kind to, at the item's level.
  `orch`, `operator` and `held` mail the orch that verdict's instruction.
  Any other verdict, and a kind no row covers, mail the orch an information instruction.
- **Rationale:** D6 to D11's executors are not built in this part (Goal), so their items reach the orch through D4 under the rows as they read today.
  The dobby's existing executors, the piecer, the triage agent and the knock-off, still act inside `internal/dobbyengine` before they hand a line on.
  Through card 10's wrapping, every line they hand on reaches the module.
- **Applies to:** cards 7, 9, 10

### Decision: where the rule applies

- **Decision:** the rule is `orchroute.RunPostReceiver` (card 5).
  `orchcli.postNotice` and `orchcli.PostAsProgram` apply it to each post that carries a run tag, and `creelcli`'s `post --parent` applies it too (card 6).
  The resolvers `Asker`, `From`, `FromPair` and `Destination` are unchanged.
- **Rationale:** D3's Bound says the reroute changes the receiver only.
  `Destination`'s other callers, `lym loom decision add --by parent`'s parent check (`internal/loomcli#decisionParent`) and the tidy agent's nearest orch, must keep the orch.
- **Applies to:** cards 5, 6

### Decision: where D1's dobby acceptance test runs

- **Decision:** the test of a dead-driver run notice reaching the orch only through the module at `halts`, and as today at `off`, is a case of `internal/beamcli#TestHubDobbyDeps_RunMailsCarryTheRunsAutonomy` (card 10).
  It is not a new test in `internal/dobbyengine`.
- **Rationale:** the hand-off is wired in `beamcli`'s unexported `hubDobbyDepsStarting`, which no `dobbyengine` test can reach.
  `dobbyengine` cannot import `autonomyengine`, since `autonomyengine` reads `dobbyengine`.
  That beamcli test already drives the dobby's run notice post over a real hub and an in-process creel daemon.
  `dobbyengine`'s own change is the chase line's question id (card 8).
  The module's per-tick hook is the existing `Deps.Tick`.
  The record's added entry "D1 dobby acceptance test lives in beamcli" carries this.
- **Applies to:** cards 8, 10

### Decision: the module's test runs at tier0

- **Decision:** `TestModule_RelaysAQuestionThroughTheOrch` (card 9) is tier0, where the record's acceptance criterion names tier1.
- **Rationale:** the test spawns nothing: an in-process creel store and scheduler over `creelfake`'s delivery and clock, and temp directories.
  `PATTERN-test-speed` puts a test at the lowest tier that fits, and a PATTERN constraint wins over the record's wording.
  The record's added entry "autonomyengine module test at tier0" carries this.
- **Applies to:** card 9

### Decision: lines that are not this dobby's seams

- **Decision:** `[beam drained]` keeps its current path.
  It is posted by the beam's pawl run (`internal/pawlengine/beamawait.go`, wired with `orchcli.NotifyOrchAt` in `internal/loomcli/pawlwiring.go`), not by a dobby seam, and it carries no run.
- **Rationale:** D1 hands over each Post seam the dobby has to the orch, and pawl's post is none of them.
  The `beam-drained` row reads `lym` at `halts` and `full` today, so the line asks the orch to settle nothing.
- **Applies to:** card 10

### Decision: no PATTERN entry changes here

- **Decision:** the plan carries no `## PATTERN changes`.
- **Rationale:** the decision record has no `## PATTERN changes` section.
  Its constraint says `PATTERN-autonomy-table` changes "as listed below", but it lists nothing.
  The orch's role text still renders the table in this part.
  Every new branch asks `stopclass.Decide`.
  The stamp strip in card 7 uses `slices.Contains` over `stopclass.Levels()`, which the level scan admits.
- **Applies to:** all cards

### Decision: the plan tier0 budget

- **Decision:** the new and widened tier0 tests add about 1.4 seconds to one tier0 run, against the budget of 60:
  - card 1: under 0.01
  - card 2: 0.05
  - card 3: 0.3
  - card 4: 0.41
  - card 7: 0.1
  - card 8: under 0.01
  - card 9: 0.5
- **Applies to:** cards 1, 2, 3, 4, 7, 8, 9
