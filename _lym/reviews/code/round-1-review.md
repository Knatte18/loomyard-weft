---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: internal/shedcli/parity_test.go#seedRunForTest
    summary: "seedRunForTest's doc comment still says every case driving a verb through lym shed calls it first, but the loom-side steps now take their seed from the scenario setup's shedrun.WriteSeed"
    fix: "In internal/shedcli/parity_test.go, replace the doc comment above func seedRunForTest (lines 69-71) with one that states only what it does, for example: \"// seedRunForTest writes runID's seed under the pair rooted at cwd, naming recipe, t.Fatal-ing on failure.\" Drop the sentence claiming every case driving a verb through \"lym shed\" calls it first; the file header (lines 13-16) already states the seed rule."
    origin: lens:code-affected-set
  - id: F2
    severity: NIT
    class: consistency
    location: internal/shedcli/parity_test.go#TestParity_Scenario
    summary: "TestParity_Scenario's doc comment pins a tally, The order matters three times, which goes stale when a step adds or drops an ordering dependency"
    fix: "In internal/shedcli/parity_test.go, in the doc comment above func TestParity_Scenario, replace the line \"// The order matters three times.\" with \"// The order matters where a step leaves state a later step would see:\" and keep the three sentences after it unchanged."
    origin: handler
---

### [LOW] seedRunForTest's doc comment names callers it no longer has

**Location:** `internal/shedcli/parity_test.go:69-71`
**Issue:** The comment says "Every case driving a verb through \"lym shed\" calls this first".
After the fold, the scenario setup seeds the shared pair at `shedrun.SelfRunID` through `shedrun.WriteSeed` directly (`parity_test.go:426`).
Only the two batten steps call `seedRunForTest` now (`parity_test.go:246`, `:339`).
The diff rewrote the file header's seed sentence for the new arrangement but left this comment's claim false.

### [NIT] Ordering comment pins a count

**Location:** `internal/shedcli/parity_test.go:409`
**Issue:** "The order matters three times." is a tally that prose rules forbid.
A new step with its own ordering dependency would make it false, and nothing would catch that.
The three dependencies it introduces are accurate against the code:
the stale-stamp step must come first because a stamped hub skips the reconcile,
the run step needs the pair with no status file,
and the lightweight-wiring step leaves a broken pair config and so runs last.
I found no unstated dependency.
The stale-stamp step leaves `code.max_bounces: 2` in the hub base `loom.yaml`, and both sides of each later parity call read that same file.
The seed step's tapestry seed at `some-run` is read by no later step.
The pause step's `PauseAfter` is overwritten by the last step's fresh status seed.

## Focus directive, settled

- **Shared task pair, step by step.** Each step either seeds the state it asserts on (status file) or holds the lock it needs for the length of the step (`holdRunLock` releases through the step's own `t.Cleanup`).
  The stale-stamp step's busy refusal writes no status file (`internal/shedverbs/doc.go:46`), so the run step still meets an absent status file.
  The batten steps run in the prime worktree, each under its own slug.
  No step can now pass for a reason other than the one it names.
- **Lightweight-wiring step, run last.** `armAt` (`internal/loomcli/arm.go:282-308`) resolves the seed and the recipe, and then the full `wire` fails at the model-spec parse, before `loomPreRun` or any leftover state can refuse.
  The non-zero exit of `shed run` still comes from the broken `loom.yaml`.
  The test pins only a non-zero exit, as it did before this diff.
- **runBoth steps.** Neither path can answer a refusal caused by leftover state.
  The run step reaches `loomPreRun`'s missing-status refusal (`arm.go:599-600`).
  The busy steps refuse at the run-lock probe.
  Status and pause read a freshly seeded status file.
  Batten's state-done step reads its own slug's status.
- **Stale stamp, folded.** The step's assertions match the deleted test's word for word.
  The step still fails without the shed reconcile.
  `shedcli`'s `resolvePersistentPreRun` is the only reconcile on the shed path (`internal/shedcli/cli.go:192`): `loomcli.ArmAt` → `armAt` reconciles nothing, so loom's strict load would refuse the moved key before the busy probe.
  Running the step first gives it the unstamped hub the deleted test had.
- **Doc comment and file header.** Each stated dependency holds against the code. The only defect is the tally in F2.
- **Scope and measure.** The package now holds one `hubforge.CopyHub` and one `hubforge.AddPair` (`parity_test.go:419-420`).
  Every other test builds only a `t.TempDir` location with no git.
  The change description's figures match `lym gate report --slug test-fold-shedcli`:
  - Before is the tier-2 baseline of 329 processes and 329 git calls.
  - After is 167 and 167, from call 1797753058907384065-403769 on the farm host, at 08:51:01. It came after the tip commit 95db7fb (08:50:17) and passed 69 tests with 0 failures.
  - The two earlier calls are the build-fault call and its repeat, both of which the record's added entries allow.
  - Top-level tests went from 18 to 17, matching the package's `Test` functions apart from `TestMain`.

## Rejected

- The file header's "Every case here is tier 2" against `tiergate.Require(t, 1)` predates this diff: the header line and the deleted test's tier are both unchanged, so it is not this diff's defect.
- Any finding about the lightweight-wiring proof pinning only a non-zero exit instead of the config refusal is rejected: that assertion predates the diff, and the diff leaves the refusal's cause unchanged.
