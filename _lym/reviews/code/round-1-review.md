---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/beamcli/create_integration_test.go:28
    summary: The new template copies in beamcli and boardengine are taken after boardkit.InstallReplay, against PATTERN-test-isolation's rule that a test installing a process-global seam takes its copies first
    fix: "In each test or helper below, take the hub copy before the replay install, the order the same diff already uses at internal/battencli/beamfork_integration_test.go:86-87. beamcli, swap the two lines so `h := hubforge.CopyRegistered(...)` comes first and `boardkit.InstallReplay(t)` follows it: create_integration_test.go:28-29, deps_integration_test.go:96-97, 232-233 and 269-270, land_integration_test.go:28-29, rootdrive_integration_test.go:31-32, status_integration_test.go:37-38, and landingHub at dobbydeps_integration_test.go:712-713. boardengine, where the install sits in the parent test ahead of parallel subtests that copy: delete `boardkit.InstallReplay(t)` at pushreplay_integration_test.go:107 (TestPush_BoardReplay) and at originreconcile_integration_test.go:496 (TestReconcileOrigin_OwnedElsewhere), and call `boardkit.InstallReplay(t)` in each of their subtests right after that subtest's hub copy (the CopyRegistered sites at pushreplay 116, 231, 270, 307, 341, 361, 390 and originreconcile 553, 608, 624, 668, 697, and after the CopyHub or newReconcileHub call of every other subtest of those two tests, so each subtest that reads the replay still installs it). Unverified: that no subtest of those two tests reads the replay before its own copy; read each subtest body when moving the call."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/battencli/hubtemplates_integration_test.go:2
    summary: The file header says a copier starts with its pairs made and pushed, but the new beamOnlyHub holds the beam b added with SkipPush
    fix: "In the header's second line, replace `starts with its pairs made and pushed.` with `starts with its pairs made.`"
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/beamcli/export_test.go:1
    summary: The file header names only the in-process creel daemon helper, but the file now also exports the BeamHub and TaskHub registrations
    fix: "Replace the header line with `// export_test.go exposes the hub-template registrations and the in-process creel daemon helper to the package's external tests.`"
---

### [BLOCKING] Template copies taken after the Bolt replay install

**Location:** `internal/beamcli/create_integration_test.go:28`, with the same order at the other beamcli sites and in boardengine's `TestPush_BoardReplay` and `TestReconcileOrigin_OwnedElsewhere`.

**Issue:** `pattern/PATTERN-test-isolation.md`, Hub fixtures, states: "A test that installs a process-global seam takes its copies before installing it."
`boardkit.InstallReplay` is a once-only, process-wide registration of the Bolt replayers.
The diff turns each `CopyHub` + `AddPairWith` site into a `CopyRegistered` of a template whose build function runs fabric verbs (`AddPairWith`, and `PushPairAnchored` in `pushedPairHub`).
Yet it leaves the copy after the install in eight beamcli sites and in the subtests of two boardengine tests whose parent installs the replay first.
The same diff moved the copy ahead of the install in battencli's `beamfork_integration_test.go`, so the ordering is applied unevenly.
The code-correctness fork and the code-affected-set fork both traced `PushPairAnchored` and found its replay-dependent path (`goneEntryEnded`, `pushclassified.go:798-822`) unreached on a fresh pair's first push.
So today's templates come out the same either way.
The finding stands on the constraint's text, which the instruction makes BLOCKING for any violation, however small.
The two packages are one defect in method, filed once.

### [LOW] battencli template file header claims every pair is pushed

**Location:** `internal/battencli/hubtemplates_integration_test.go:2`

**Issue:** The header reads that a copier "starts with its pairs made and pushed".
The diff adds `beamOnlyHub`, whose beam `b` is added with `SkipPush: true`, so the header is now wrong for one of the file's templates.

### [LOW] beamcli export_test.go header misses the new exports

**Location:** `internal/beamcli/export_test.go:1`

**Issue:** The header says the file exposes the in-process creel daemon helper.
The diff adds `BeamHub` and `TaskHub` to it, so the file header no longer tells a reader what the file holds.

## Rejected

- Code-scope fork: no scope findings. I agree: every hunk traces to D1, D4, D5 or D9 or is forced by one that does, and D3 and the fabriccli ruling need no diff change.
- Code-correctness fork: no correctness findings. I agree after checking the nil group hub against every step that is not wrapped (`stepRunRowCommand_ReportsATimeoutAndAnExitCode` never reads `h`), the slug moves, and the anchor view-action order.
- A finding on `pushedPairHub`'s build running code a Bolt replay changes: not raised. The fresh pair's priming push does not reach the replay or the run ledger (`pushclassified.go:798-822` runs only for a branch gone from origin), so the build's result does not depend on the registration.

Holistic checks that found nothing:
- The D9 outcome and its index entry agree, name both part slugs, keep the `git-lookups-in-process` item, and leave the restructure to `batten-fabric-test-restructure`.
- Every new registration has at least two copiers. `beamRunHub` has its two table rows, and fabriccli's `beamHub` has the anchor step and `TestCommand_PullHub`.
- The D3 second clones stay per test.
- The change description's D7 figures and the census-based remainder meet the half-target and full-target bars for beamcli and boardengine.
- The change description's merge-danger call is `two-way` and `tests`, and fits a test-and-doc-only diff.
