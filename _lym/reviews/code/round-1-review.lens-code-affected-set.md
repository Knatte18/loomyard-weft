```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For every change in the diff I traced the callers, tests, docs, contracts and rule documents that read or describe it.

**Per change, the set found and whether it is covered:**

1. **`battenshed.stopHold` exported as `StopHold`.**
   - Set: its batten caller at `internal/battenshed/stophold.go:35` (`eligibleStopHold`), its new caller at `internal/beamcli/dobbyrunwatch.go:72`, its test `internal/battenshed/stophold_test.go:35`, and the package doc at `internal/battenshed/doc.go:68`.
   - Covered. A repo-wide grep finds no remaining `stopHold(` reference. The new production caller in beamcli satisfies `PATTERN-test-only-code`.
2. **`dobbyengine.RunWatchDeps.ArbiterHolds` seam and the run watch's held-stop branch.**
   - Set: the field doc at `runwatch.go:39-42`, the package doc at `internal/dobbyengine/doc.go:499-501`, the test fake at `runwatch_test.go:94`, the hub wiring at `dobbyrunwatch.go:74`, the dobby paragraph in `docs/overview.md:947`, and the `[run watch]` bullet in `contracts/orchrole/orch-role.md:145-147`.
   - Covered. A nil seam holds nothing, so any other place that builds `RunWatchDeps` keeps today's behaviour. The orch-role bullet promises no line for every stop, so delaying the line leaves it accurate. `contracts/orchrole/role-run-calls.md:56-57` and `role-chases.md:11` already say to settle a held stop "once its hand-on reaches you or that deadline has passed", which matches the new timing.
3. **Run watch seams moved out of `dobbydeps.go` into `dobbyrunwatch.go`.**
   - Set: the call site at `dobbydeps.go:584`, plus `pairLocation` (`dobbydeps.go:1247`), `dobbyProgram`, `orchcli.NotifyRunFrom` and `runAutonomyStamps.stamp`, which the moved code reuses.
   - Covered. The file-length ratchet entry for `dobbydeps.go` is lowered to 1410 at `cmd/lym/filelength_test.go:31`, as `PATTERN-file-length` requires. The verify gate checks the exact count.
4. **The Go driver no longer posts the "Nothing to answer" outcome line; it logs the settle instead (`internal/sheddriver`).**
   - Set: the `arbitrate.go` file header, the `arbiterSettled` type doc and the `arbitrate` doc (all updated), the `goDriver` field doc at `drive.go:221`, the call site at `drive.go:301`, the test table fields and rows in `drive_test.go`, the driver package doc `internal/sheddriver/doc.go`, `docs/overview.md:1922-1928`, and the orch contracts `contracts/orchrole/role-run-calls.md:12-14` and `orch-role.md`.
   - Covered. No doc, spec, stencil or contract still says the parent hears an outcome line or "Nothing to answer". `sheddriver/doc.go` and `overview.md:1928` describe only the decision record and the resume. In the tests, `wantNoNotice` is still used by the row at `drive_test.go:576`, and `orchRecorded` is still read by the fake at `drive_test.go:1099` and set by many rows. The removed rows only pinned how the dropped post was delivered, so they are no loosened check.
5. **`docs/overview.md` dobby sentence.**
   - Covered: it now says the stop is told only once the run's arbiter no longer holds it, which matches `dobbyengine/doc.go`.
6. **Commit messages and departures.**
   - Both commits carry a `Root-Cause:` trailer that names the defect the diff removes, not a symptom: `03e869e5e` (the run watch owed a line for every stop without asking about the arbiter) and `13912ffe7` (the driver posted the outcome line).
   - No `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed.
7. **Declared PATTERN changes.**
   - The directive declares none, and the diff touches no `PATTERN.md` or `pattern/` file. Nothing is owed.

**Findings:** none.

**Tool calls:**
1. A grep for wording about the outcome line and the arbiter settle across the repo, specs and stencils, and for the remaining `stopHold` callers, `OrchRecorded` and `Notify` docs. My context had no search of the docs and specs for the removed post's wording.
2. A grep for files that mention the run watch, and for arbiter lines in the orch-role contracts. I needed the orch-facing descriptions of run watch lines and held stops.
3. A grep of `contracts/orchrole/orch-role.md` plus reads of `role-run-calls.md:50-60` and `role-chases.md:5-15`, to check the contract wording on held stops.
4. A read of `contracts/orchrole/orch-role.md:140-160`, the `[run watch]` bullet, to check whether it promises a line for every stop.
5. A grep of the arbiter lines in `docs/overview.md` and `internal/sheddriver/doc.go`, to check the driver docs for the removed outcome post.

I created no throwaway repository.
