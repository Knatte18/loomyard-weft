---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The review asked to leave orch-role.md:44 as it is; F3 asks to name the numbered sender there, so that line changed for F3. The role-raddle-split.md paragraph is rewritten as proposed."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- F1, F3 (commit `25b7d5f9a`): `contracts/orchrole/role-raddle-split.md` now says a raddle agent's question is one of two asks.
  The first is the approval ask, which names the proposal file and carries the split.
  The second asks the orch to put a decision into the Sketch's record and approves nothing.
  The steps that follow apply to the first ask only.
  Both that file and `contracts/orchrole/orch-role.md` name the sender as `<shortname>:<slug>:raddle` or `<shortname>:<slug>:raddle-<n>`.
  F1 is marked fixed differently because `orch-role.md:44` changed for F3, where F1's `fix` said to leave it.
- F2 (commit `7cb8f83bb`): in `internal/relayengine/answerer.go`, `offerAnswerer` reads the record and checks for a held answerer before the `answererMaySettle` guard.
  The guard now stops only new starts.
  No test was added or changed; the existing raddle block of `TestRelay_AnswersAQuestionAtEveryLevel` has no answerer entry and still passes.
- F4 (no commit; the file is under `_lym`): `_lym/landing/summary.md` has `**Blast radius:** raddle`.
  `lym loom validate-description` reports ok.

Verification: `lym gate test --guards ./internal/relayengine` passed in tier0, vet, and the guard step of tier0 and tier1.
`lym loom lint-comments --base bc805978b` reports ok.

## Self-check

Three forks ran and each returned "no findings":
- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
