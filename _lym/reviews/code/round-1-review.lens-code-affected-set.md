```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I looked for what reads, asserts or describes it outside the changed lines.

**Per change, the set found and whether it is covered**

1. `tentedHalt`, which was a `Finalize` method and is now a package function taking deps, producer and prefix.
   - Callers: `finalize.go:585`, `finalize_pr.go` (the reopen path and `dropRecordedPullRequest`), and `prreview.go:173` and `:203`. All are updated.
   - No test calls `tentedHalt` or `fz.tentedHalt` directly. Covered.
2. `HaltTented`'s meaning now covers PR-Review as well as Finalize.
   - Consumers of the kind: none outside landingshed. The only other "tented" string is a shuttle log key (`shuttleengine/tentingrestart.go:129`), which is unrelated. `TransientHalt` does not list the kind, so no driver re-runs it.
   - Docs: the `landingshed/doc.go:204` and `deps.go` `Tented` comments are updated, and `docs/tenter-network.md` has a PR-Review/Finalize bullet. `docs/overview.md` says nothing about tented landing halts. Covered.
3. `landDeps.Tented` and the refusals at the top of `prOpen`, `prUpdate` and `prClose`, plus the tent check in `openForReview`.
   - Constructors: the only `landDeps{` literal is in `hubLandDeps` (deps.go), which wires `tenting.Inside`. Its callers are `dobbybeamland.go:30`, `dobbyagents.go:173` (the describer's record path), `dobbydeps.go:650` and `:1120`, and `cli.go:885`. All inherit the field.
   - In-process callers of `prUpdate`/`prOpen`: `describe.go:75` (`recordDescription`) and `land.go:293`/`:311`. Both are covered by wrapping, and the refusal text carries the host-shell way forward.
   - Docs: `beamcli/doc.go` gains the `ready` and `pr` lines, and `docs/tenter-network.md` gains bullets. Covered.
   - Stencils: `contracts/orchrole/role-beams.md:28-79` tells the orch to run `lym beam describe`, `pr open`, `pr update`, `pr close` and `ready`. It says nothing about these now refusing inside a tent, or about not retrying them. Uncovered; see F1.
4. `closeOpenPullRequest`'s signature gains a `tented bool`.
   - Callers: `pullrequest.go:51` and `:78`, and `teardown_test.go:1681`. All are updated.
   - Docs: the `pairteardown/doc.go` line and the `docs/tenter-network.md` bullet. Covered.
5. `docs/tenter-network.md`: the claim that only four writers refuse is removed and replaced with bullets.
   - Other prose about tent refusals: the `contracts/stencils/*`, `orchrole` and `plugins/ly/skills/board/SKILL.md` lines speak only of selfreport and the intake close, so nothing stale remains. The "only these four" and "a tent makes no GitHub write" claims appear nowhere else in docs or contracts. Covered.
6. Repository rules.
   - `PATTERN-refusal-way-forward`: every new refusal or warning has a trailing `way forward:` clause naming an operator step from a host shell, not a denied form.
   - `PATTERN-github-auth`: no new `pullrequest` importer.
   - `PATTERN-leaf-packages` and `PATTERN-fabric-boundary`: not touched.
   - Covered.
7. Declared PATTERN changes: the directive declares none, so nothing is due.
8. Commit messages (the range has four commits): there is no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed, since no check was loosened and nothing departs from a pattern.

**Findings**

- **F1: LOW, consistency.** Location: `contracts/orchrole/role-beams.md:28-79`.
  - The orch's beam role text sends the orch to `lym beam describe`, `pr open/update/close` and `ready`. Inside a tent these verbs now refuse, and their way forward is an operator step, but the role text gives no instruction not to retry.
  - The tented intake close does have that instruction, at `contracts/stencils/beam/beam-template-intake.md:52`: "A close that refuses because it runs inside a tent is not retried:".
  - Evidence: role-beams.md lines 33, 58 and 76, and beam-template-intake.md line 52.
  - Weak: the refusal message already tells the operator what to do. Whether this is in scope is the handler's call.

Out of my lens: no commit in the range carries a `Root-Cause:` trailer. Whether the goal counts as a bug fix is for the handler.

Tool calls:
1. Grepped for `HaltTented`/"tented" consumers and for docs or stencils that mention both tents and the PR writers. The manifest had no consumers of the halt kind.
2. Grepped for tests calling `tentedHalt`/`closeOpenPullRequest` and for docs pairing PR-Review or Finalize with tents. I needed test callers of the changed signatures.
3. Grepped `overview.md`, `sandbox-hub.md`, the board skill, the final-summary spec and the stencils for tent claims about GitHub writers. I needed prose outside the diff.
4. Grepped stencils, orchrole and skills for instructions to run the beam PR verbs. I needed the agent-facing text reached by the new refusals.

I created no throwaway repositories.
