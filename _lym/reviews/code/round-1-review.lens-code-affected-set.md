```yaml
lens: code-affected-set
outcome: reported
```

No PATTERN changes declared; no trailers on the range's commits.

Per change, the set I found and whether the diff covers it:

1. **`watchStop` no longer counts a `done` child as a stop** (`internal/dobbyengine/runwatch.go:285-295`). These read or describe the behaviour:
   - `watchRun`'s dedup (`runwatch.go:204-211`): covered, nothing there to change.
   - `doc.go:192-195` run-watch section: updated, covered.
   - `TestRunWatch` rows that assert a done child (`AChildDoneIsNoStopAndACancellingRunIsOne`, `StopsTellsOnlyTheStops`, `RowsTellsEveryChange`, `BattenBlockedAtLandOverADoneChildPostsItsLine`): updated or still correct, covered.
   - `template.yaml:9` `run_watch` comment ("which changes … stops, rows or off"): needs no change, covered.
   - `docs/overview.md:862` ("one per stop"): still true at that level of detail, covered.
   - `pattern/PATTERN-config-layers.md:125`: only names the key, not affected.
   - `contracts/orchrole/orch-role.md:102-105`: updated, covered.
   - `contracts/orchrole/orch-role.md:364-365`, After landing ("a landing that succeeds sends nothing, bar one records-stop line"): **not covered**, see the finding below.
   - `contracts/orchrole/role-autonomy.md`: has no run-watch or landed-line wording, not affected.
2. **New constant `childStateDone`** (`runnotice.go:43-44`): its one reader is `watchStop`. Covered.
3. **orch-role `[run watch]` passage now says a `landed` line is no stop**: read against the same document's "Investigating a stop" (`orch-role.md:112`, "A stop is a notice…") and against After landing (`orch-role.md:364-365`). The After landing line is left contradicting it, covered by the same finding.
4. **Commit messages and departures**: neither commit in the range (`c9b4ce4fb`, `5307cab25`) carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. None is needed: the task is an enhancement, and the edited expectations follow the requested change rather than loosening a check.
5. **Declared PATTERN changes**: the directive declares none, so nothing is owed.

Findings:

- **severity:** LOW
  **class:** consistency
  **location:** `contracts/orchrole/orch-role.md:364-365`
  **summary:** After landing still tells the orch that "a landing that succeeds sends nothing, bar one records-stop line". At `beam.run_watch: stops`, the default, every normal landing now sends exactly one `[run watch] … landed` line, which the diff's own passage at `orch-role.md:103` names, and through which the board entry wants the orch to hear of each landing. The diff changed the `[run watch]` passage but left this contradicting sentence in the same document.
  **evidence:** `contracts/orchrole/orch-role.md:365` against `orch-role.md:103`; board entry Idea, bullet 3; `runwatch.go:214-222`, where the landed line is owed unless `beam.land_notice` is on.

Tool calls:
1. `grep` for run-watch mentions across the repo's md, yaml and tmpl files: my context held no full list of the docs and stencils that describe the run watch.
2. `grep` in `contracts` and `internal` for stop and "sends nothing" wording, plus a trailer check on the range's commit messages: to find stencils that describe stops or landings, and to confirm there are no trailers.
3. `grep` of `role-autonomy.md` for landing and run-watch wording: the autonomy contract was not in my context, and the board entry's `unattended` point might be described there.
