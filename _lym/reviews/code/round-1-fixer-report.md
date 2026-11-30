---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Reworded every named place, but not the proposed sentence that parent commits an earlier merge-in brought are left to the gate that merge-in ran: the lock-free merge-in (mergeUnlocked) and failAsCulprit merge without gating, so the summary says which earlier merge-ins gate and which do not."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "Restored the line, but shortening this task's own wording could not make room: its only wording in Long is the 17 bytes the cap was exceeded by, and usage strings do not count. Three neighbouring phrases were tightened instead, with no information dropped."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed sentence, that every tier of a --tier0-base call records form base, is false for a call that runs every tier whole: tier0BaseScope and allScope then return form all. The added sentence says both."
---

## What changed

- **F1:** the revision is now described as the task's merge base with the parent before the merge-in.
  Changed in the change description, `internal/landingshed/finalize.go` (field comment, `gateAndFix` doc, Info log),
  `internal/landingshed/doc.go`, `internal/gatecli/doc.go`, `pattern/PATTERN-gate-slot.md`,
  `internal/gateslot/template.yaml`, and the comment and row names of `TestFinalize_NarrowsTheGateToTheDiff`.
- **F2:** `TestGateTest_Scopes` gained a table of five calls:
  no kept tier0, another scoper, an inert-only diff from the revision, an inert-only diff from the merge base
  (`allScope` taking precedence), and a revision that is no ancestor of HEAD, made with `git commit-tree`.
  Red check, `lym gate test --tier 1 ./internal/gatecli -- -run 'TestGateTest_Scopes/--tier0-base'`,
  with all five branches broken at once, each row reaching only its own:
  - `no kept tier is tier0`: failed on an unwanted derivation line.
  - `a scoper other than go`: failed with exit 1 on a `--guards needs the go scoper` refusal.
  - `an inert-only diff from the revision`: failed on the missing inert line.
  - `an inert-only diff from the merge base`: failed because tier1 and the guard step ran where nothing should.
  - `a revision that is no ancestor of HEAD`: failed because tier0 ran no command and the guard step ran.
- **F3:** `computeScope` prints that explicit targets replace the key's scope, so `--tier0-base` narrows nothing.
  The pattern and the change description say the same for a darn Finalize.
- **F4:** restored the summary-line sentence in the `test` help.
- **F5:** `**Door:**` is `one-way`, and a Bounds bullet gives the reason.
- **F6:** the package doc says which `--tier0-base` calls record form `base` and which record `all`.
- **Self-check follow-up:** the `gateAndFix` doc and log, `internal/landingshed/doc.go` and the change description,
  as the lines below record.

`lym gate test` passed for tier0 and tier1 over `internal/gatecli`, `internal/landingshed`, `internal/gateslot`
and `cmd/lym`, with tier0 rerun after the help text was shortened and `internal/landingshed` rerun after the
self-check changes. `lym loom validate-description` passes.

- **Comment-wrap repair:** the round's gate found one wrapped comment line in `internal/gatecli/doc.go`
  and ran no test.
  The sentence on when a landing gate takes `--tier0-base` is now two sentences, one per line.
  `lym gate test --tier 0 ./internal/gatecli` passed afterwards.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW (darn exception missing from the `landingshed` comments and log): fixed.
- fix-consistency, LOW (the summary does not say what runs when the lock-free merge-in brought the commits): fixed.
- fix-proposal, LOW (Finalize's log and docs still claim a narrowing on a darn tree-scoped call): fixed, same change.
- fix-affected-set, LOW (the F3 sentence has no twin at the other sites): fixed, same change.

## For the parent: how often tier0 narrows

Not a finding of the review, and no code was changed for it.
`Finalize.Call` merges the parent with the lock free (`mergeUnlocked`) before it merges again under the lock.
Only the second merge's result selects the gate.
So when the parent moved before the first merge and not after it, the locked merge-in is up to date,
and the gate runs whole unless another verify passed that tree.
tier0 narrows through `--tier0-base` only when the parent moves between the two merges.
This was read from the code, not measured.
It may be much less than the title "when the parent moved" intends; the change description's Bounds now state it.

## Disputed

None.

## Deferred

None.

## Rulings

None.
