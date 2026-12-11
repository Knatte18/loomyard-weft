```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: tracing each change in the diff to the decision that asks for it.

**Decisions**
- G1 (Goal, "Detect a _tenter/ change at the Bolt pull"): asks for a changed-paths result on `Pull`/`PullThenCommitWritten` and a notice from each pull caller. The Added after Discussion entry replaces it.
- G2 (Goal, "No detached pusher inside a tent"): asks for a nil return inside a tent in `SpawnDetachedPush`, plus a fabric broad flow test.
- A1 (Added after Discussion, parent, 2026-12-11) asks for:
  - a dobby tick that compares the content of `_tenter/` against the state it last saw, kept in a machine-local record under `.lym/`;
  - the tenter approve line posted to the prime orch, once per change;
  - no changed-paths result and no notice seam in any pull caller;
  - for the second half, only the `SpawnDetachedPush` test under `tenting.Inside`.

**Changes and what they trace to**
- C1. `tenting.PolicyFingerprint`, its test, and the package doc line (`internal/tenting/tenting.go:224-259`, `tenting_test.go:86-146`) → A1, the content comparison.
- C2. `tenting.ConfigDirOf`, and `ForAgent` switched to use it (`tenting.go:224-227,274`) → forced by C4. The watch and `ForAgent` must name the same config directory, so the path goes into one helper.
- C3. The dobbyengine watch:
  - `tenterpolicy.go`, `Deps.TenterPolicy` and the `daemon` fields (`loop.go:264-267,597-603`);
  - the step in `tick` (`loop.go:920`) and `State.TenterPolicy` (`state.go:83-84`);
  - the doc.go section and `tenterpolicy_test.go`.

  These trace to A1: a dobby tick that compares content against a state record. That record is the dobby State under the worktree's `.lym/beam/` (`internal/dobbyengine/geometry.go:59`), so it meets "machine-local record under .lym/". Posting only on a changed digest and recording after a successful post meets "once per change".
- C4. `beamcli.hubTenterPolicy` and the prime-only wiring (`dobbyprime.go:41-60`, `dobbydeps.go:666`) → A1. The line names `confinement.ApproveLine()`, so it carries the tenter approve line. It goes out through the prime dobby's `Deps.Notice`, which reaches the autonomy module and then the nearest live orch, the prime orch for the prime dobby (`dobbydeps.go:544`, `loop.go:150-152`). The tenting-switch gate narrows when the watch reads; no approval is due while the switch is off, so this adds no scope.
- C5. The `beamcli/doc.go` lines and the `dobbyprime.go` file header → forced by C4.
- C6. `TestSpawnDetachedPush_StartsNoPusherInsideATent` and the file header line in `internal/fabricengine/broadsync_test.go` → G2, and A1's second half.

**Decisions and the changes that build them**
- G1: nothing, as A1 requires. The diff adds no changed-paths result to fabric's pull paths and no seam to any pull caller.
- G2: C6. The check itself is already in the code, which the commit message of 3e9ded3f and A1 both state.
- A1, dobby-tick content watch: C1, C3, C4, with C2 and C5 forced by them.
- A1, test-only second half: C6.

No findings. Every change traces to A1 or G2, or is an edit a traced change forces. Every point of A1 has a change that builds it, and the diff builds none of G1's superseded parts.

Tool calls:
1. grep for `StatePath:` and `StateFileName` in beamcli, dobbyengine and internal/: to find where the dobby state record lives, which A1's "under .lym/" turns on. My context did not have it.
2. grep for `StatePath` in `internal/dobbyengine`: the first grep missed the definition. This found `geometry.go:59`, which places the record under `.lym/beam/`.

I created no throwaway repositories.
