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
    reason: "The proposed part, fmt.Sprintf(\"%s %s\", strings.Join(kept, \", \"), noteKeptFriction), renders as 'path a friction note changed since Master spawned, kept as written', which does not read as a sentence since the note opens with its own article. Each kept path gets its own part as 'path: note' instead, the form the pending way forward's findings clause uses."
  - id: F5
    disposition: fixed
---

# Round 1 fixer report

## Changes

- F1: `isFrictionNote` is now `isKeptFrictionNote` and reports false for a path that does not exist, so a deleted friction note takes the restore step.
  Both callers are updated, as are the comments that stated the old rule and the `accept-audit` help.
- F2: `TestAcceptPendingAudit_RecordsSidePath` has the rows `DeletedFrictionNote`, `MixedFrictionAndRecord` and `NoBaseFrictionNote`, and an `extra` field for a second path.
- F3: the commit of F1 to F4 carries the `Root-Cause:` trailer.
- F4 (fixed differently): `splitRecordsSidePaths` also returns the kept notes, and a refusal names each as `path: note` before the records restore step.
- F5: `TestWebsterGeometry` pins `FrictionDir`.

Commits: `84f591617` (F1, F2, F3, F4), `2a5008afa` (F5), and two follow-up commits from the self-check.

Verification: `lym gate test --tier 1` passed on `internal/websterengine`, `internal/webstercli`, `internal/hubgeom` and `cmd/lym` before the first commit, with the new rows run and passing.
`--tier 0` on the same packages failed once on the `accept-audit` help length (2007 bytes against 2000), and passed after the shortening.
After the follow-up edits, which change only comments and help text, `--tier 0` passed on `internal/websterengine`, `internal/webstercli` and `cmd/lym`.

## Self-check

- fix-code-correctness, LOW, help text "edited" does not cover a new note: fixed as proposed.
- fix-consistency, MEDIUM, `doc.go` states the old keep rule: fixed as proposed.
- fix-consistency, LOW, `geometry.go` states the old keep rule: fixed as proposed.
- fix-consistency, MEDIUM, help text "edited" does not cover a new note: fixed as proposed ("A new/edited friction note"), merged with the correctness lens's finding.
- fix-proposal, MEDIUM, `doc.go` and `geometry.go` state the old keep rule: fixed as proposed, merged with the consistency lens's findings.
- fix-proposal, LOW, help text "edited": fixed as proposed, merged.
- fix-affected-set, MEDIUM, `doc.go` states the old keep rule: fixed as proposed, merged.
- fix-affected-set, LOW, `geometry.go` states the old keep rule: fixed as proposed, merged.
- fix-affected-set, LOW, help text "edited": fixed differently, with the wording "new/edited" from the other lenses rather than "A written friction note there clears as is", merged.

Every lens returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
