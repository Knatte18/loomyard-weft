```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the goal points of the decision record, which holds only the imported Goal and no `Added after Discussion` entries.

**Per change**
- **C1.** `internal/gatecore/green.go`: `ExactTreeOnly` is removed from `InertCarryFacts`, and `CarriesOverInert` no longer refuses on it. Traces to Goal Expected item 2: a parent move of inert paths alone does not restart the gate.
- **C2.** `internal/gatecli/green.go`: `newestWholeAncestor` takes `ranOnTreeOnly`, and `carriesOverInert` passes `g.exactTreeOnly` to it. Traces to item 2; it is the carry for Finalize's key, limited to entries that ran on their tree.
- **C3.** `internal/gatecli/scope.go:848`: `diffBaseGroups` passes `false`. Forced by C2's signature change.
- **C4.** Comment and doc edits to match the new behaviour: `internal/gatecli/green.go` (comments on `exactTreeOnly`, `openGreen`, `subtract`, `carriesOverInert`), `internal/gatecli/doc.go` (lines 324–326 and 578), and `docs/dotnet-hub.md:168-170`. Forced by C1 and C2, which made the old text stale.
- **C5.** Tests:
  - the new `TestGreenRunSubtract_InertCarry` in `internal/gatecli/green_integration_test.go`, with its file-header line;
  - the signature update in `internal/gatecli/green_test.go:439`;
  - the removed `ACallThatStandsOnItsOwnTreeCarriesNothing` row in `internal/gatecore/green_test.go`.

  All are forced by C1 and C2: tests of the traced change and callers it made stale.

No change traces to nothing, so the diff adds no unrequested scope.

**Per goal point**
- **Item 1.** The parent holds still for a running Finalize gate, through a landing queue or a hold. No change builds it.
- **Item 2.** A parent move of inert paths alone does not restart the gate. Built by C1 and C2, with C3–C5 following from them.

**Findings**

1. **MEDIUM, class `decision`.** Location: Goal Expected item 1, against the diff as a whole.
   - **Summary:** No change in the diff builds item 1. No `Added after Discussion` entry or ruling in the record covers leaving it out, and the commit message does not mention it.
   - **Where the writer explains it:** only the change description does, under the design decision "Holding the parent still while a landing gate runs needs no new mechanism". It says the parent lock and the landing queue already hold the parent still during the locked pass. It also says the lock-free pre-verify is the one gate that runs while the parent can move, and that it is now covered by the inert carry for inert-only moves alone.
   - **What remains uncovered:** a non-inert parent move under a pre-verify still restarts the gate. Item 1's hold, letting a sibling land only after the running Finalize lands or fails, is not given to the pre-verify.
   - **Who decides:** whether the existing lock and queue satisfy item 1 is the parent's call. The fixer cannot settle it, because adding a hold to the lock-free pre-verify would reverse its stated purpose: a failure is fixed with no lock held.
   - **Fix:** leave the code in place and defer this finding to the run's parent. The parent either rules that item 1 is met by the existing lock and queue, or files the pre-verify hold as a board note for a new task.
   - **Evidence:**
     - `_lym/discussion/decision-record.md`, the Goal's Expected item 1, and its empty Scope and Decisions sections.
     - `_lym/landing/summary.md`, the design decisions.
     - `internal/landingshed/doc.go:55`, `:61` and `:75`.
     - `internal/landingshed/finalize_preverify.go:1-3` and `:24-27`.
     - The commit message of 93e18c8b.

Tool calls:
1. A grep of `internal/landingshed/doc.go` for the parent lock, the queue and pre-verify. My context held only the header of `finalize_preverify.go`, not how Finalize's locked pass holds the parent; I needed that to judge whether existing code already meets item 1.

Throwaway repositories created: none.
