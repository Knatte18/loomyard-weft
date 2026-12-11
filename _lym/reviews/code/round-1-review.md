---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    location: docs/dotnet-hub.md:140
    summary: The Inert paths section still says Finalize's gate takes no inert carry, contradicting the new behaviour and the diff's own edit at lines 168-170 of the same file.
    fix: "In docs/dotnet-hub.md, replace the two lines starting \"Finalize's gate takes no such carry:\" (lines 140-141) with a sentence saying Finalize's gate takes such a carry only from a pass a run made on the ancestor's tree, never from an entry an earlier carry wrote, and on its own tree reuses only a pass of that tree or of a tree the format step alone turned into it."
    origin: lens:code-affected-set
  - id: F2
    severity: MEDIUM
    class: consistency
    location: internal/gatecore/green.go:47
    summary: The GreenOpening.ExactTreeOnly field doc (line 47) and the OpenGreen doc (line 53) still say the landing key carries only a pass of its exact tree, which the diff's inert carry for Finalize makes false.
    fix: "In internal/gatecore/green.go, reword the ExactTreeOnly field comment (line 47) to say the call reuses on its own tree only passes run on that tree, formatting differences aside, and carries over inert-only history only from an ancestor's pass that ran on the ancestor's tree; reword the OpenGreen doc line 53 (\"The key that lands a change carries only a pass of its exact tree, formatting differences aside.\") to the same effect, matching the greenRun.exactTreeOnly comment at internal/gatecli/green.go:399-403."
    origin: lens:code-affected-set
  - id: F3
    severity: MEDIUM
    class: decision
    location: internal/landingshed/finalize_preverify.go#preVerify
    summary: The Goal's Expected item 1 (the parent holds still while a Finalize gate runs) has no change in the diff and no record entry accepting its omission; the lock-free pre-verify still reruns over a non-inert parent move.
    fix: Leave the code in place and defer this finding to the run's parent, who either rules that the existing parent lock and landing queue meet item 1 (the change description's argument), accepting that the lock-free pre-verify still reruns over a non-inert parent move, or files a hold for the pre-verify as a board note for a new task. The fixer makes no change for this finding.
    origin: lens:code-scope
---

### [MEDIUM] dotnet-hub.md's Inert paths section still excludes Finalize from the inert carry

**Location:** `docs/dotnet-hub.md:140`

**Issue:** Lines 140-141 read "Finalize's gate takes no such carry: it reuses a pass only of the exact tree it lands, or of a tree that the format step alone turned into it."
After this diff a `finalize` call carries a whole tier over inert-only history from an ancestor's ran-on-tree entry (`internal/gatecli/green.go:602`),
and the diff's own edit at lines 168-170 of the same file says so.
The doc now contradicts itself.

### [MEDIUM] gatecore's ExactTreeOnly and OpenGreen docs still describe the exact-tree-only rule

**Location:** `internal/gatecore/green.go:47`

**Issue:** The `GreenOpening.ExactTreeOnly` comment says the call "stands only on passes of its own tree, formatting differences aside",
and the `OpenGreen` doc says "The key that lands a change carries only a pass of its exact tree, formatting differences aside."
The diff updated the matching comments in `gatecli` (`greenRun.exactTreeOnly`, `openGreen`) but left these two, which are now false.

### [MEDIUM] Expected item 1, holding the parent still, is neither built nor recorded as settled

**Location:** `internal/landingshed/finalize_preverify.go#preVerify`

**Issue:** The decision record holds the imported Goal alone, with no `Added after Discussion` entry or ruling.
Item 1 asks that the parent hold still while a Finalize gate runs.
The diff builds only item 2, and the commit message does not mention item 1.
The change description argues that the parent lock and landing queue already hold the parent still during the locked pass,
and that the lock-free pre-verify (`finalize_preverify.go:1-3`, `:24-27`) is now covered for inert-only moves.
A non-inert parent move under a pre-verify still restarts the gate.
Adding a hold there would reverse the pre-verify's purpose, a failure fixed with no lock held, so the call is the parent's.

## Rejected

- Pruning of a ran-on-tree base by more than `greenWholeCommitsKept` carry-written entries: the Finalize call then runs, the safe direction, and reaching it needs 20 inert-only moves with no real run.
- Test economy of `TestGreenRunSubtract_InertCarry` at tier 1: its rows need real git history for `allInertSince`, row 1 fails on the base code, and no existing test covers a Finalize call or an ancestor entry a carry wrote.
