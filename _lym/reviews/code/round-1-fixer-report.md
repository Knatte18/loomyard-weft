---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed sentence, that every edit of a waiting issue is then refused once, is false when the retried verb names the issues anew, since they then get the retry's time; the message instead says to read each waiting issue again after the retry."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Fixer report, code review round 1

## Changes

Commits: `f9bef6d91` (F1, F2, F4, F5, F6), `bba909733` (F3), `6b067bf9c` (F7), `b9080d2f4` (F4, from the self-check).

- **F1:** the waiting record keeps the naming time and the refusal time apart (`refused_at`).
  `RecordRefusal` replaces `RestartReading`, and `ReadingTimes` replaces `ReadableSince`.
  An import takes the new optional key `reread_since`, and an agent session's refusal prints its value.
  The import's help and `Use` line, the intake spec, both package docs, the overview and `docs/security.md` follow.
  One change goes beyond the proposal: `NameWaiting` does not name an issue that already has a refusal.
  Without that, a naming after the refusal of a never-named issue would let a blind repeat pass.
- **F2:** `intakeStart` records as named only the untrusted issues `named_waiting` does not hold.
- **F3:** `WaitsForVetting` says that a reading from before the first naming does not count.
- **F4:** the errors name the record's path, and a file that does not decode gets "delete and retry".
  No test was added, as the finding asked.
- **F5:** `missing.json` records GitHub's answer for `cli/cli` issue 99999999, taken on 2026-12-26.
- **F6:** the two package lines in `docs/overview.md`.
- **F7:** the header of `hubissues_realgithub_test.go`.

F1's unverified point, that no other test pins the list of import keys: `payload_test.go` compares the `Use` line with the declared keys, `help_test.go` lists no field for `intake import`, and the gate passed.

`TestRepo_ReadsRealGitHub` was not run.

## Red checks

Each new row of `TestIntakeFlow` failed in tier0 with its code broken, and the breaks were restored.

- `AgentRepeatOfARefusedImportStaysRefused`: judged every caller against the refusal's time; exit 0, want 1.
- `ATimedStartDoesNotNameAnIssueNamedBefore`: the start named every untrusted open issue; exit 0, want 1.
- `VettedImportWhoseEditsAreNotReadWritesNothing`: the edit read's error was dropped; exit 0, want 1.
- `AgentImportAfterANewReadingImports`: `reread_since` was ignored; exit 1, want 0.
- `ANamingAfterARefusalDoesNotCountAsAReading`: `NameWaiting` named a refused issue; exit 0, want 1.

## Self-check

- fix-code-correctness, MEDIUM, F4's "refused once" is false after a renaming: fixed with own change (merged with the next two lines).
- fix-code-consistency, MEDIUM, the same defect: fixed with own change.
- fix-proposal, MEDIUM, the same defect: fixed with own change.
- fix-proposal, LOW, the operator's blind repeat after an agent's refusal passes: fixed with own change.
  The behaviour is the review's F1 design and stays; `docs/security.md` now names the case as a remaining risk.

All three forks returned a report.

## Disputed

## Deferred

## Handed to the parent

## Rulings
