```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens. I challenged each proposal the fixer carried out as proposed, F1 through F9.

**Finding 1 — MEDIUM — the F2 carry-chain test re-escalates a finding the parent already ruled in scope.**
- Changed text: `internal/shedadapters/bouncerdecision.go`, `withCarriedHanded` and `carriedHandedReason`. `parentFindings` and `RecordInScopeContinue` in `internal/shedadapters/circling.go` use them through `handedFindings`.
- Case I built:
  1. Round 1's fixer hands F1 to the parent.
  2. The parent runs `continue --in-scope F1`, so the round-2 fixer takes F1 as fixer work.
  3. Round 2's review carries F1 as F3, class `design`, still open.
  4. `carriedHandedReason` follows `carries: F1` back to round 1's `to-parent` entry, so F3 is handed again.
  5. Round 2's Bouncer then routes F3 to the parent with cause decision, although the parent already ruled it in scope.
- Evidence: the chain test never consults `InScopeFindings` for the earlier round. The code's own comments say an in-scope finding is carried "outside class decision" as fixer work, so a decision-class finding does not re-escalate after an in-scope ruling. The chain makes a handed finding behave differently from that.
- The `TestBuildRoundContext` row F2 proposed covers only the deferred case, so this case is untested.
- The chain should stop at, or skip, a link whose earlier round recorded an in-scope ruling for that id.

**Finding 2 — LOW — the F1 proposal changes the cause on an unreadable ledger.**
- Changed text: `escalateUndecided`, the condition `len(handed) == 0`.
- Case: a round with a handed finding and a ledger that cannot be read now escalates with cause `decision`. Before, `blockingEscalationDetail` returned `unreadable=true`.
- Evidence: the `decision` path calls `decisionRefusal`, which does not carry that unreadable flag into the escalation record. This is probably acceptable, since the brief still prints every BLOCKING finding, but the unreadable-ledger signal is dropped.

**Finding 3 — LOW — the F3 reword leaves the arbiter stencil's rulings section naming decision findings only.**
- Changed text: `contracts/stencils/loom/loom-template-arbiter.md` lines 78 and 132 now name handed design findings.
- Case: the `## Your rulings` text at lines 98–100 still says "every decision finding the board entry and the decision record do not settle". An arbiter reading that section does not list a handed design finding under `rulings`, which contradicts line 78.
- Evidence: the unedited line 98 of the stencil, as I read it earlier.

**Finding 4 — LOW — the F7 spec sentence overstates what happens after an accept.**
- Changed text: `contracts/specs/shed-recipe-spec.md`, "keeps cause `decision`, whatever its open BLOCKING entries".
- Case: the cause stays `decision` at first escalation. A recorded accept over an open BLOCKING entry of another class goes through `holdAcceptOverOpenEntries` in the soft-cap window. That retires the accept and re-escalates with cause `budget`.
- Evidence: `holdAcceptOverOpenEntries` in `bouncerdecision.go`.

**Finding 5 — LOW — the F5 test reads the real machine gate layer.**
- Changed text: `TestBurlerGeometry`, the `GuardsAccepted_*` rows.
- Case: `gateslot.LoadConfig` also loads the machine-layer file under the real home directory, so a tier0 test is not hermetic. The scoper is a guard key closed to that layer, so the expected values are unaffected in practice.

F4, F6, F8 and F9 hold up against the cases I tried.

Tool calls made: none. My context already held every file I needed. I created no throwaway repositories.
