```yaml
lens: code-affected-set
outcome: reported
```

My lens is code-affected-set: find everything outside the touched lines that the diff's changes leave wrong.

**Affected set, per change:**
- **`ParentLockDeps.PauseRequested` renamed to `ConsumePause`:**
  - Covered: callers `parentguard.go`, `envkit.go`, `finalize_unlocked_test.go`, `guardedrows_test.go` and `parentguard_test.go`.
  - Covered: the seam lists in `wiring_seams_test.go` and `battencli/wire_seams_test.go`.
  - Not stale: the `PauseRequested` fields still in `battencli` (`wire.go:1281`, `land.go:164`) belong to battenshed's own deps, not `ParentLockDeps`.
- **New halt text ("that pause is now cleared; way forward: run \"lym loom resume\"…"):**
  - Covered: the assertions in `parentguard_test.go` and `guardedrows_test.go`.
  - Covered: no stencil or doc quotes the old goto way forward (grep of `*.md` under `internal` and `contracts`).
- **Behaviour change: the lock wait now clears `pause_after`/`pause_after_by` from loomcli, outside Shed:**
  - Covered: `cli.go` pause help and `landingshed/doc.go`.
  - Not covered: `contracts/specs/loom-status-spec.md`, both the key table and the `pause_before`/`pause_after` section.
  - Not covered: the field-ownership comment on `internal/shedengine/status.go`'s `Status` type.
  - Covered: `sheddriver/relaunch.go` `AdmitRelaunch` still holds. It compares against the conditions recorded at spawn, and the halt's spawn comes after the clear.
- **`landingdeps.go` split into `landingparentlock.go` and the lowered ratchet:**
  - Covered: the ratchet entry is 1061, which matches `wc -l`. The file is still over the cap, so the entry stays, as `PATTERN-file-length` requires.
  - Covered: the moved functions are verbatim apart from the `ConsumePause` body and one doc line.
- **Commit messages:** no `Pattern-Departure:` or `Loosened-Check:` trailers. The `Root-Cause:` trailer names the defect the diff removes.
- **Declared PATTERN changes:** none declared, so nothing to check.

**Findings:**

1. **MEDIUM · consistency** — `contracts/specs/loom-status-spec.md:99-101`, `:67`, `:65`.
   - The status contract now says something false about `pause_after`. It says the key "stays recorded across a halting outcome or a producer error", that "A fired condition pauses the run and clears both keys", and in the table that it is "cleared with pause_before".
   - After this diff, a `pause_after` naming the row waiting for the parent lock fires mid-row. It ends in a blocked halt, not a pause, and only `pause_after`/`pause_after_by` are cleared, while `pause_before` is kept.
   - Evidence: the spec lines above against `internal/loomcli/landingparentlock.go:76-77` (`cur.PauseAfter, cur.PauseAfterBy = "", ""`).
   - Fix: add the lock-wait firing as its own case in the spec's `pause_after` paragraph and its table row.

2. **MEDIUM · consistency** — `internal/shedengine/status.go:205-208`, the field-ownership comment on `Status`.
   - The comment says Shed clears `PauseBefore` and `PauseAfter` together, only in the persist that records `StatePaused` for a fired condition and in Goto's persist.
   - An outside writer, `internal/loomcli/landingparentlock.go:72-81`, now clears `PauseAfter` and `PauseAfterBy` alone, under the status lock. The ownership statement no longer holds.
   - Evidence: `internal/shedengine/status.go:205-208` against `landingparentlock.go:76-77`.

3. **LOW · consistency** — `_lym/landing/summary.md`, the second Design decisions bullet.
   - It claims the clear "matches how the engine treats a fired `--before` or `--after` at a row boundary, which also clears the condition".
   - The engine's fired-condition persist clears all four condition keys and records `StatePaused` (`internal/shedengine/persist.go:162-167`).
   - The new path clears only `pause_after` and its label, and leaves the run blocked. The summary should name the difference rather than claim a match.

Outside my lens, for the handler: `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` is listed under "Changed tests left unrun", and the change description has no account of tests it did not run.

I created no throwaway repositories.

Tool calls:
1. Grep for leftover `PauseRequested` seam uses and copies of the halt text in docs and stencils. My context held only the diff's own hits.
2. Grep of `*.md` under `internal` and `contracts` for parent-lock pause or goto wording, and a read of `battencli/wire.go:1275-1285` to see which struct its `PauseRequested` field belongs to. My context had neither.
