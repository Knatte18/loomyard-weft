```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change, I list what reads, calls or describes it, and whether the diff keeps that set right.

**Per change, the affected set:**

1. **`gateslot.Config.MeasureCall` returns `""` on a hub with no tier.**
   - Callers: `internal/loomcli/darnwiring.go:345` passes the empty value through to `DarnInputs.MeasureCall`. Its comment at :338 was updated. Covered.
   - Tests:
     - `internal/gateslot/config_test.go:1055`: row updated. Covered.
     - `internal/loomcli/wiring_darn_test.go:330-368`: has no no-tier row, but none of its rows asserts the old no-tier output. Not left wrong.
   - Docs:
     - The doc comment at `internal/gateslot/tiers.go:536` was updated. Covered.
     - The package doc `internal/gateslot/doc.go:194-197` describes the no-tier key and says the call renderers "render only a form the hub's config can run". It names `MeasureCall` nowhere, and an empty return asks the agent to run no call, so the doc is not left wrong.
   - Stand-in: `internal/shuttleparity/seats.go:221-223` is **left wrong** (finding F1).

2. **`DarnTable` no longer refuses an empty `MeasureCall` for a gated writer.**
   - Its doc (`internal/darnengine/spec.go:99-104`) and the `DarnInputs.MeasureCall` field doc (:82-86) were updated. Covered.
   - Its tests in `spec_test.go`: the refusal row was dropped and a rendering row added. Covered.
   - Callers `darnwiring.go:363` and `shuttleparity/seats.go:218` need no change.

3. **The gated Step 4 fragment branches on `measure_call`.**
   - The fragment's own header comment (lines 8-9) was updated. Covered.
   - The marker pin `contracts/stencils/markers_test.go:73` was updated to `nil`. That is correct: `TopLevelMarkers` walks only `Root.Nodes`, and `measure_call` now sits inside an `IfNode`. Covered.
   - Fill path: `internal/stencil/stencil.go:312-344` (`presentButEmptyBranchMarkers` and `confidentlyTrue`) skips the false branch, and `missingkey=error` passes because the key is present but empty. The gate run passed. Covered.
   - Embed doc `contracts/stencils/stencils.go:64-70` ("bar two single runs of the writer's own … The measuring run's call fills its measure_call marker") is still true where a call exists. It does not mention the no-tier case, but that is not wrong. NIT at most; not raised.
   - Stencil wording against the amended board entry, for hubs that declare tiers:
     - Kept: the `tier3` leave rule, the `{args}` re-run rule, the `IsTestProject` rule and the "learn it from a test in the tier" rule.
     - The shell-process and raw-command rules were moved before the branch, and "for it" became "for either", which is broader.
     - Nothing was dropped or weakened. Covered.
   - `contracts/stencils/darn/darn-template-write.md` and `contracts/specs/implementer-spec.md` hold no measuring-run wording. Unaffected.

4. **Commit messages, departures and PATTERN.**
   - The range has no `Pattern-Departure:` trailer, and my directive declares no PATTERN changes, so there is nothing to land.
   - The stencil names no config key, so `PATTERN-config-key-names` is not engaged.
   - `PATTERN-stencil-ownership` holds: the wording lives in the stencil, read at call time.
   - The `Root-Cause:` trailer names the defect the diff touches (`MeasureCall` plus the fragment). The `Loosened-Check:` trailer's cause belongs to the tests lens and the handler.

**Findings:**

- **F1 — LOW, `consistency`, `internal/shuttleparity/seats.go:221-223`.** The comment on `measureCallStandIn` reads "It is the call a hub with no tier gives its darn-write key." After this diff, `Config.MeasureCall` returns `""` for a hub that declares no tier (evidence: `internal/gateslot/tiers.go:543-545`, `internal/gateslot/config_test.go:1055`), so the comment is now false. Fix: reword it to say what the stand-in is (for example, the call a tiered hub whose darn-write tier takes no targets gives), or drop the claim.

No throwaway repositories were created.

Tool calls:
1. Grep of the darnengine, gateslot, loomcli and shuttleparity `doc.go` files, plus docs, PATTERN and specs, for measuring-call wording. The manifest had no package-doc read.
2. Grep of the darnengine non-test files and the gateslot `doc.go` for "measur" or "no tier", plus a listing of the stencil `.md` files that name the gated fragment. Needed to find any remaining doc that describes the changed behaviour.
3. Read of the measuring wording in `darn-template-write.md` and `implementer-spec.md`, and of `gateslot/doc.go:185-200`. Needed to judge whether those docs are left wrong.
