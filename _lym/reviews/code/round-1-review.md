---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/orchcli/start_test.go:749
    summary: The TestStart_Refusals row for a missing shortname record now stubs fixedOrchStrandName and asserts only the stub's own text, so no test checks the real refusal or its `lym fabric shortname` way forward any more, and no Loosened-Check trailer covers the loosening.
    fix: "Keep the stubbed row in TestStart_Refusals, since it still pins that an unformable name stops the start before any withdraw round. Move the dropped check into a tier1 test that reaches the real orchroute.FixedStrandName: over a hubforge.CopyHub hub with the shortname record removed (the old row removed filepath.Join(fabriclayout.BoardDir(hub), fabriclayout.ShortnameFileName)), call orchroute.FixedStrandName on the hub's location and assert that the error holds both \"no usable shortname record\" and \"lym fabric shortname\". Prefer a row or an assertion in an existing tier1 test of internal/orchroute (asker_integration_test.go or runpost_integration_test.go) over a new top-level test. Unverified: whether either of those tests has a table the row fits; that removing the file from BoardDir makes fabricengine.ReadShortname over BoltDir report not found, as it did for the old row; and that the moved assertion fails once the shortname check in FixedStrandName is broken."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: _lym/landing/summary.md:12
    summary: The board entry's Idea names orchroute.StrandOf, but the diff uses orchroute.FixedStrandName, and neither the change description nor a commit says why.
    fix: "Add one bullet under `## Design decisions` in _lym/landing/summary.md saying that the receiver calls orchroute.FixedStrandName, the fixed-name branch of orchroute.StrandOf, because StrandOf answers an empty name when the orch state records no strand (a first bring-up), and answers reed's stored name for a recorded GUID, while this path is reached only when reed lists no orch strand."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:23
    summary: The diff edits TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet (tier0, cmd/lym), the latest passing verify did not run it, and the change description does not list it among the tests left unrun.
    fix: "Add to _lym/landing/summary.md, under `## Tests`, a line saying that TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet was not run, with the call that runs it: `lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'`."
---

### [MEDIUM] Missing-shortname refusal no longer tested against the real code

**Location:** `internal/orchcli/start_test.go:749`
**Issue:** At the review base, the row removed the hub's shortname record and asserted `"shortname record"` and `"lym fabric shortname"` against the message the real code produced.
The rewritten row injects `errors.New("orch: the hub has no usable shortname record ...")` through the seam and asserts `"no usable shortname record"`, which is the stub's own text.
The way-forward assertion is gone.
No other test reaches the real refusal: `TestLaunchRemoteControlName_UnlistedStrandTakesTheFixedStrandName` covers only the prime's success path, and no `internal/orchroute` test mentions the shortname.
No commit in the range carries a `Loosened-Check:` trailer.

### [LOW] Departure from the Idea's StrandOf route is not recorded

**Location:** `_lym/landing/summary.md:12`
**Issue:** The Idea says to build the unlisted name "through `orchroute.StrandOf`".
The diff calls `orchroute.FixedStrandName` (`internal/orchcli/cli.go:332`).
That is the sound choice: `StrandOf` answers `""` when the orch state records no strand (`internal/orchroute/walk.go:31-33`), and for a recorded GUID it answers reed's stored name, not the worktree's own name.
The summary says nothing about why it differs from the named route.

### [LOW] Edited ratchet test not listed as unrun

**Location:** `_lym/landing/summary.md:23`
**Issue:** The round's `Changed tests left unrun` section names `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`.
The summary has no account of tests left unrun.

## Focus settlement

- **The receiver and its name source.** In every state a bring-up can reach, `FixedStrandName` answers the receiver that the Seen and the Idea's goal ask for.
  - With no orch state, `StrandOf` would answer `""`, and a withdraw on an empty name would be wrong.
  - With a GUID recorded that reed's state holds under another name while the listing misses it, `StrandOf` would answer the stored name. `FixedStrandName` answers `<shortname>:<slug>:orch`, which agrees with `orchAgentName` (`watch.go:42`) and `launchRemoteControlName` (`remotecontrol.go:88`).
  - Where the departure should be recorded is F2.
- **New failure paths of `FixedStrandName`.**
  - A missing shortname still fails before `newCreel`, any withdraw or any strand removal, and still names `lym fabric shortname` (`walk.go:79`). It no longer ends with "then run `lym beam start` again"; `PATTERN-refusal-way-forward` binds only webster, shed and loom, so that breaks no rule.
  - A `PrimeName` failure in practice cannot first appear here: `wireCLI` already calls `fabricengine.PrimeName` and refuses through `refuseNonPrime` on its error (`cli.go:266-277`), before any caller of `relaunchStrand` runs.
- **Siblings.** `orchroute.StrandOf`, `launchRemoteControlName` and `orchAgentName` already formed the slugged name. The diff leaves no orchcli site that builds a beam's receiver without its slug. The builders elsewhere that name the prime's orch on purpose are outside this diff.
- **Tests.**
  - `TestOrchInBeam`'s new assertion runs the production closure (`wireCLI` sets it, and the test never overrides it), and it would have recorded `tst:orch` on the old code.
  - It is a tier1 test, and the round's unrun list names no `orchcli` test.
  - The missing coverage of the real refusal is F1.

## Rejected

- Lens code-correctness F1 (an unwrapped `PrimeName` error on the unlisted path, with no way forward): `wireCLI` resolves `PrimeName` first and refuses on its error (`internal/orchcli/cli.go:266-277`), so a bring-up reaches `orchReceiver` only after that call has succeeded. Only a `git worktree list` that fails between the two calls could reach this path, and that is no defect of this diff.
