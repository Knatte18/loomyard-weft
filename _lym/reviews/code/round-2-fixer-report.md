---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The self-check showed the proposed account misleads: session e9a41a51 has the fixer running its own gate call for the 3 minutes before the hibernation. The report and the note say that, then the expired login, instead of counting those minutes as time behind a stuck fixer, and they mark the draft in the input box as the orch's account only."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Fixer report, round 2

## Changes

Commits `36eadce6c` (F1 to F5) and `87445ace5` (F3, from the self-check).

- F1: the report's run 2 of `sbone` gives the approval, the second refusal, the two starts that passed and that the cause is not established.
  The first decision finding no longer says `sbone` was held until the approval, and a new finding names `tenting-approved-policy-refused`.
  The index entry and the change description say the commit was refused after the approval; the description counts eight findings.
  New board note `tenting-approved-policy-refused`; `area-trial-sand-a8d11e-decisions` lists it.
- F2: `shuttle.tenting=false` written with `lym config shuttle --layer default` in `cs` and `sbone`, and read back from each hub's `_bolt/_lym/config/shuttle.yaml`.
  `lyt` still reads `true`.
  The `cs` write was refused from the prime worktree's root, since its anchor is `dotnet/`, and succeeded from there.
  The report's Setup, the change description and the decisions note say on in `lyt` only.
- F3: the report's gate paragraph and third decision finding, and the body of `tented-stuck-writer-no-revive`.
- F4: the report gives the orch's reason for not answering and mail 8799; the finding and the change description say the same.
- F5: Setup lists the builds in order and bounds `lyt`'s.

The source records were read before the edits: the approval records, the writer's, orch's and fixer's sessions, the `cs` window trace,
the `_bolt` build commits, mail 8799 and the comment on `Check` in `internal/tenting/tenting.go`.

No code or test changed. `lym gate test --guards` passed before each commit; its computed scope was empty, and the guard tests passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM, "held each hub for under two hours" in the change description: fixed.
- fix-code-consistency, LOW, the same claim in the note `tenting-git-policy-missing`: fixed.
- fix-proposal, MEDIUM, the same claim in the change description: duplicate of the first, fixed.
- fix-proposal, MEDIUM, the fixer was running its gate and not stuck: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None. The ruling F2 quotes is the review's `fix` key, carried out as F2's fix.
