```yaml
lens: code-affected-set
outcome: reported
```

Restating my task: the code-affected-set lens, covering what the diff's changes force outside the lines they touch.

**Per change: the affected set I found, and whether the diff covers it**

- **`childHalt` renamed to `recordedHalt` with path parameters (`battencli/dobbynotice.go`).**
  - Set: `readNoticeChild` and the new `BattenRunHalt`. Covered.
  - A grep for `childHalt` finds no other caller.
- **New `BattenRunHalt`, `ArbiterAttempts`, `ArbiterStrandLive`, `ChildDriverLocked`, and new `SevereDeps` seams (`Arbiters`, `ArbiterLive`, `ChildDriverLock`, `BattenHalt`).**
  - Set: production wiring in `beamcli/dobbydeps.go` `severeDeps`, and the test harness in `severe_test.go` `newSevereHarness`. Covered.
  - The `doc.go` package doc is updated. Covered.
- **Changed signatures of `severeRun`, `readRunStall` and `chaseStall`.**
  - Set: only callers inside `severe.go`. A grep finds no caller outside it. Covered.
- **New `StallState.Kind` values (`arbiter`, `unsettled`) and key shapes in the dobby state record.**
  - Set: readers of `Severe.Stalls`. Only `dobbyengine` reads them; `waitreminder.go:71` reads `Severe.Posts`, whose shape is unchanged. Covered.
- **The chase lines and post lines of the new kinds (`[dobby chase]`, `[operator] severe halt`).**
  - Set: the orch's contract `contracts/orchrole/role-autonomy.md` § Chases, and `orch-role.md:103`, which only points to it.
  - Not covered: see finding 1.
- **`beam.halt_chase_min` now times the unsettled-halt stall, and the arbiter stall is chased after `driverStartGrace` instead.**
  - Set: the template comment at `internal/dobbyengine/template.yaml:16` and the field comment at `config.go:129-130`.
  - The template comment is not covered: see finding 2.
- **`shuttleengine.LiveStrandsOf`.**
  - Set: its own test and `battencli.ArbiterStrandLive`.
  - PATTERN-agent-addressing holds: names parse through `agentname`.
  - PATTERN-shuttle-provider-seam holds: nothing engine-specific is involved.
  - Covered.
- **PATTERN-daemon-wakeups.** No new loop or ticker: every new check runs inside `severeHalts` on the probe tick. Covered.
- **Declared PATTERN changes.** The directive declares none, so there is nothing to check.
- **Commit messages and departures.**
  - The range has no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed.
  - It also has no `Root-Cause:` trailer: see finding 3.

**Findings**

1. **MEDIUM · consistency · `contracts/orchrole/role-autonomy.md:66-73`**
   - The orch's Chases contract still lists only three stalls a `[dobby chase]` line names: a `settle: orch` halt, a dead driver and an unanswered question.
   - It is silent on the two new stalls:
     - the arbiter stall, which is chased after the start grace and not after `beam.halt_chase_min`;
     - the unsettled-halt stall, whose way forward reads "settle the stop yourself as a hand-back of the arbiter" or "settle the halt".
   - It is also silent on batten-row halts.
   - The diff changes the lines the orch receives and leaves the orch's instructions describing the old set.
   - Evidence: `role-autonomy.md:66-68`; the chase lines are in `severe.go`'s `chaseLine`, cases `stallKindArbiter` and `stallKindUnsettled` (diff 003, lines 332-337).
   - Fix: add both stalls, and the arbiter stall's grace timing, to the § Chases list.
2. **LOW · consistency · `internal/dobbyengine/template.yaml:16`**
   - The `halt_chase_min` comment lists the stalls it times as "a halt handed to the orch, a dead driver past its respawn cap or an agent's unanswered creel question".
   - That list now misses the unsettled-halt stall, which waits this interval in awake time.
   - It also implies every chased stall waits this interval, but the arbiter stall does not.
   - Evidence: `template.yaml:16`; `stopstall.go`'s `chaseDue` and `stallElapsed`.
   - Fix: name the unsettled halt, and say an arbiter stall is chased after the start grace instead.
3. **MEDIUM · consistency · commit `e88084483` (range `3174f82e1..HEAD`)**
   - The decision record's Constraints frame issue #319 as a bug, and the change description says the change addresses it.
   - No commit in the range carries a `Root-Cause:` trailer; the rubric's "Root cause of a bug fix" bullet makes that a finding.
   - Evidence: the `git log` output of the range; `decision-record.md:75`; `summary.md`, first bullet.
   - Fix: either add a commit that carries a `Root-Cause:` trailer naming the defect this part removes, or state that this part only reports the stall and fixes no bug.
   - The handler should weigh whether this part, D4 and D5, counts as "fixing a bug" at all: the render failure belongs to D2 and D3, in another part.

I created no throwaway repositories.

Tool calls:
1. Grep for callers of `childHalt`, `severeRun`, `chaseStall` and `readRunStall`, for readers of `StallState` and the stall kinds, and for docs that mention the chase. The context did not show callers outside the diff.
2. Grep of the orch contracts' chase text, the `halt_chase_min` config and template references, and the `Severe.Posts` readers. These were outside the manifest.
3. Read of `role-autonomy.md:60-110`, `orch-role.md:98-110` and `config.go:125-132`, to judge whether the contract and the config comments are stale.
