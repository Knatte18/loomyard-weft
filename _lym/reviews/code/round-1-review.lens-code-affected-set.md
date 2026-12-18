```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: what the diff's changes force outside the lines it touches.

**Per change, the affected set and whether the diff covered it**

- **Waits on release offers now use the chaining rule** (`planOffers`, the `ReleaseOffer.Waits` doc in boardengine). The set:
  - autonomyengine `releaseOffer.Waits` doc (release.go:78): not covered, still says module label.
  - `offerLine`, the actual draft-offer line text, and its doc (release.go:339, 350): not covered.
  - `release_test.go:296,300`, which asserts the old wording: not covered.
  - `lym board release-offers` help (releaseoffers.go:36): not covered.
  - docs/overview.md:2728: not covered.
  - The draft-offer stencil: covered.
- **Triage note waits now overlap on touches** (beamcli `triageNotes`, triageagent `releaseWaits`, dobbyengine `NoteView`). The set:
  - triage spec and items.go doc: covered.
  - dobbyengine/doc.go:917–918: not covered.
  - docs/overview.md:1162–1163: not covered.
  - beamcli/dobbyintake_integration_test.go:38: its doc describes the label rule and still holds through the label fallback, so it is fine.
- **`Sibling` JSON shape** (`labels` becomes omitempty; `paths` and `unpathed` added) and the removal of `SharedModuleLabels`:
  - The only consumers are the boardcli notice and the boardengine tests. Both are covered; no other caller found.
- **Sibling notice wording**:
  - cli_test, boardcli/doc.go, the upsert/batch/merge/set-deps help and the SKILL.md: covered.
  - The upsert Long says the notice "asks to chain siblings". That is wrong for a label-only notice; the handler or correctness lens owns it.
- **New `touches` key**:
  - store allowlist, replay table, cloneTasks, project refusal, triage guard and upsert help: covered.
  - The release refusal message for a touches change still names depends_on (triageguard.go:241–243). The handler owns that.
- **Ratchet `internal/boardcli/cli.go` 1455 → 1444**: matches the file's 1444 lines. Covered.
- **PATTERN entries**:
  - No declared PATTERN changes.
  - PATTERN-tolerant-records: `Task` keeps unknown keys. Fine.
  - PATTERN-fabric-boundary: git goes through fabricengine. Fine.
  - PATTERN-sole-parsers: the plan goes through planparser. Fine.
- **Commit messages**: no Pattern-Departure, Loosened-Check or Root-Cause trailers. None needed: no check was loosened and this is no bug fix.

**Findings**

1. **MEDIUM**, consistency — `internal/autonomyengine/release.go:350`
   - The draft-offer line the orch reads still says "&lt;task&gt; shares a module label with &lt;tasks&gt;", but the waits are now chosen by path overlap.
   - The changed stencil (autonomy-kind-draft-offer.md:2–5) tells the orch the line names "the tasks that overlap it" and that a label-only name is a prompt to fill `touches`. The line therefore contradicts both the stencil and the record's rule.
   - Evidence: release.go:350; diff 003 lines 8–12.
   - The test at release_test.go:300 pins the stale wording and needs the same update.
2. **LOW**, consistency — `internal/autonomyengine/release.go:78,339` and `internal/boardcli/releaseoffers.go:36`
   - The `Waits` doc comment, the `offerLine` doc and the `lym board release-offers` help still define waits as tasks sharing a module label. The diff changed what `PlanReleases` returns into those fields.
   - Evidence: release.go:78, 339; releaseoffers.go:36.
3. **LOW**, consistency — `internal/dobbyengine/doc.go:917-918`
   - The package doc still says a note's waits include the task made from each older note "that shares a module label with it". `releaseWaits` now uses `ExpectedOverlap` on touches.
   - Evidence: doc.go:918; items.go:79.
4. **LOW**, consistency — `docs/overview.md:1162-1163,2728`
   - The overview still says triage line waits and draft-offer lines name tasks "sharing a module label". The diff changes both to path overlap with a label fallback, and the overview is not updated.
   - Evidence: overview.md:1162–1163, 2728.

Tool calls:
1. Grep for "module label" across internal, contracts, plugins, docs and pattern: to find wording of the changed rule outside the diff.
2. Read of autonomyengine/release.go, the releaseoffers.go help, dobbyengine/doc.go and Siblings consumers: the offer-line consumer and stale docs were one hop beyond the manifest.
3. Grep of tests and docs/overview.md for the old wording: to find assertions and docs that pin it.
4. Read of the docs/overview.md passages: to confirm the stale text.

No throwaway repositories created.
