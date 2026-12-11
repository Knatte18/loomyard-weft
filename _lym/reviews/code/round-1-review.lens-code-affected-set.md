```yaml
lens: code-affected-set
outcome: reported
```

code-affected-set: what each change in the diff forces outside its own lines, and whether the diff covers it.

**Per change, the affected set:**

1. **areacli `newAreaRig` adds `FABRIC_SKIP_PUSH=1` to `h.env`.**
   - Covered:
     - Every rig run takes it, because `rig.env` is the embedded `h.env` (area_test.go:377, 412, 544). The clones `withSecrets`, `onFakePath`, `withAgent` and `offline` take it (area_test.go:601, 1225, 1556, 1626), and so does `other`, which is copied after the append (area_test.go:99).
     - The flag acts through `SpawnDetachedPush`, which returns nil when it is set (fabricengine/spawn.go:31). That is the pusher `Fabric.Commit` spawns (fabricengine/commit.go:46).
     - The area does not carry it inside: `keepsInArea` keeps `keptNames`, locale variables and `roots.KeptNames` (areaengine/env.go:61, 161).
     - No step of `TestArea` asserts a push into `CodeBare` or `RecordsBare`. The only matches are the grant at line 576 and the deploy refusal text at 1287, which does not depend on a pusher.
   - Not covered: the change description describes the area's environment wrongly. That is finding F2.
2. **areacli `started` early return.** Its reach is the later subtests of `TestArea`. Covered: the `t.Cleanup` at area_test.go:591 still runs `area stop`, `reed down` and the creel daemon kill.
3. **autonomyengine: `chaseUntilUnanswered` and `sweepStep` become `stepUntilUnanswered`, plus `isChaseWait` and `isSweepWait`.** Covered:
   - No caller of the removed names is left in `internal/autonomyengine`.
   - The `sweepStep` in `internal/creelengine/deliver_test.go:56` is another package's own method and is unaffected.
   - The removed helpers were not named in docs or pattern files.
4. **gatecli: `leaseCap` and `abandonGrace` removed.** Covered: nothing in the tree references either name any more.
   - The step now calls `expireLease` (detachrun.go:160), whose existing contract allows a write that moves the lease earlier.
   - A one-minute grace stays under the "a minute" bound in PATTERN-test-speed "Time is injectable".
   - Not covered: the new grace is a literal inside the step. That is finding F1.
5. **Commit messages and departures.** No commit in the range carries a `Pattern-Departure:` or `Loosened-Check:` trailer, so there is nothing to judge under those bullets. No declared PATTERN changes are rendered in the directive, so "Declared PATTERN changes landed" raises nothing. No stencil is changed.

**Findings:**

- **F1. LOW, consistency.** `internal/gatecli/detachfront_integration_test.go:633`: the passed-lease step passes the grace as the inline literal `graceEnv("1m")`.
  - Evidence: the file keeps its graces in a named const block, "The graces of the runs a flow starts" (detachfront_integration_test.go:15–21), and its caps the same way.
  - The diff deletes `abandonGrace` from that block and does not add a named grace in its place, so this one run's grace sits outside the block.
  - Fix: add a named grace constant to the block, for example `abandonGrace = "1m"` with its why-comment, and use it here.
- **F2. LOW, consistency.** `_lym/landing/summary.md:14`: the change description says the area keeps only `LYM_` variables and its grants. The code does not bear that out.
  - Evidence: `keepsInArea` also keeps `PATH`, `HOME`, `USER`, `LOGNAME`, `SHELL`, `TERM`, `COLORTERM`, `LANG`, `TZ`, the locale variables and `roots.KeptNames` (internal/areaengine/env.go:61, 161–162).
  - The conclusion still holds, because `FABRIC_SKIP_PUSH` is in none of those sets.
  - Fix: reword to say the area keeps only a fixed allow-list of host variables, which does not include `FABRIC_SKIP_PUSH`.

No throwaway repository was created.

Tool calls:
1. One grep. It searched for callers of `chaseUntilUnanswered`, `sweepStep`, `leaseCap` and `abandonGrace` across `internal`, `docs` and `pattern`, read the definition of `keptNames` in `areaengine/env.go`, and looked for push or bare-repository assertions in `area_test.go`. The manifest had the grep for the gatecli constants only, `keepsInArea` but not `keptNames`, and no search of `TestArea` for push assertions.
