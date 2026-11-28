```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, I looked for the test row that fails if the behaviour breaks.

**Per-behaviour list**

1. Accept-audit accepts a changed friction note: an edited committed note and a new note under `FrictionDir`.
   Pinned by `TestAcceptPendingAudit_RecordsSidePath` rows `EditedFrictionNote` and `UncommittedFrictionNote` (`internal/websterengine/suspect_test.go:186-187`). Covered.
2. The pending way forward notes a friction path as `kept as written` and names no restore or rm for it.
   The same rows pin it through the `wantNote` assertion (`suspect_test.go:206`). The no-restore part is pinned only indirectly: the step list must start with `1) lym webster accept-audit` (`suspect_test.go:203`). Covered.
3. A changed records-side path outside `FrictionDir`, with `FrictionDir` set, still refuses toward the restore.
   Pinned by row `UncommittedRecordOutsideTheFrictionDir` (`suspect_test.go:188`). Covered.
4. With `FrictionDir` empty, nothing counts as a friction note and the restore still applies.
   Pinned by the existing rows `EditedNote`, `UncommittedNote`, `CommittedAfterTheBase`, `DeletedAfterTheBase` and `Ignored` (`suspect_test.go:191-199`). Covered.
5. Paths are compared in link-resolved form, with `_lym` as a link into a second repository.
   Pinned by the friction rows, which run through the fixture's `_lym` link (`suspect_test.go:526-536`). Covered.
6. A mixed finding, a friction note plus another changed records-side path: the restore step names only the non-friction path, and accept-audit refuses naming only that path.
   **None.** Every row carries one path.
7. A friction note deleted since the base (committed note removed), with `FrictionDir` set.
   **None.** `DeletedAfterTheBase` runs only without `FrictionDir`.
8. A friction path with no recorded base still takes the reset route, which the summary states as a design decision.
   **None with `FrictionDir` set.** `NoBase` (`suspect_test.go:200`) runs without it.
9. Hub `WebsterGeometry` sets `FrictionDir` to `loomengine.LoomFrictionDir(l)`.
   **None.** `TestWebsterGeometry` (`internal/hubgeom/webstergeom_test.go:29-103`) asserts each other dir field but not `FrictionDir`.
10. The run-exit stuck reason (`runlevel.go:1149`) and the run-entry refusal (`runlevel.go:621`).
    Both go through `pendingFindingsText`, which behaviour 2's rows pin through `pendingAuditFindingsError`. Covered.
11. A link-resolution failure in `isFrictionNote` is propagated.
    None. It is plain error propagation, so no finding.
12. Accept-audit help text and the doc comments are static prose, exempt.

**Findings**

- **MEDIUM, design.** `internal/websterengine/suspect_test.go:186-188`: the mixed case has no row.
  The amended entry asks for a way forward that names "keeping the note and restoring only non-friction paths", but no row puts a friction note and a non-friction records-side path in one pending set and checks that the restore step and the refusal name only the non-friction path.
  Evidence: `_lym/discussion/decision-record.md:22`; the rows at `suspect_test.go:186-201` each carry one path.
- **LOW, design.** `internal/hubgeom/webstergeom_test.go:29`: nothing pins the hub geometry's new `FrictionDir` field.
  Dropping `FrictionDir: loomengine.LoomFrictionDir(l)` would silently bring back the deleting way forward in production while every websterengine row still passes.
  Evidence: `internal/hubgeom/webstergeom.go:41`; `webstergeom_test.go:68-103` asserts every sibling dir but not this one.
- **LOW, design.** `internal/websterengine/suspect_test.go:196-198`: no row covers a deleted committed note or a no-base friction path with `FrictionDir` set.
  The deleted case is now accepted, because `isFrictionNote` resolves a missing path through its ancestor. The no-base reset route the summary claims (`_lym/landing/summary.md`, Design decisions) depends on the order of `recordsSideStatus` before `isFrictionNote` (`findingtext.go:227-240`).
  Evidence: rows `DeletedAfterTheBase` and `NoBase` at `suspect_test.go:196-200` run with `frictionDir` false.

One side note outside this lens: `RunDeps.FrictionDir` (`runlevel_test.go:1669`) is a separate source of the friction directory from the new `Geometry.FrictionDir`. The affected-set and correctness lenses own whether the two agree.

Tool calls:
1. `ls` and grep over the hubgeom, webstercli and websterengine tests for `FrictionDir` and `WebsterGeometry(`: to find any test of the new geometry field or of mixed paths, which the manifest did not cover.
2. grep over `internal/hubgeom/webstergeom_test.go` for its field assertions: to confirm whether `TestWebsterGeometry` asserts `FrictionDir`.
