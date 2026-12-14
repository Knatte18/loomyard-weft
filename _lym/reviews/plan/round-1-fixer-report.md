---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "Install does not return nil on a refused verdict at the re-run of Decide: it returns a ProbeError carrying the recorded cause, so a second hub's listener that waited on the lock marks its own farm down (D6) instead of leaving it up."
  - id: F3
    disposition: ruling
    reason: "Parent ruling: card 11 drops its container paragraph, the operator runs D2's container check later, and the change description names the command and image."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed rules disagree with Decide's order: seeding the dev cause for any linked machine would down a signer that pinned or holds its own key until its first offer, and clearing on every no-install verdict would clear a dev cause on a badly signed offer. The dev cause is seeded only for a trusted key that is not the machine's own, the refused cause only for a non-zero ReleaseRunning, and a no-install verdict re-applies the seeding rule."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "Removing the manifest first loses a receiver's serial floor when a write dies part way, so an older offer could then replace a newer lym. WriteRelease removes the signature first, writes it last, and the floor is read from the manifest alone through a new ReleaseSerial."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed-differently
    reason: "The quarrycli line also names buildvcs, which the probe calls and which the same list names for other modules."
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
---

# Plan round 1, fixer report

`lym loom validate-plan` passes on the final plan, with informational findings only.
No test or code exists yet for these cards, so nothing was run or red-checked,
including F1's unverified point that the widened row fails without the `newRelay` check.

## Changes

- F1, card 9: `hub.newRelay` joins the Edit list and refuses a lease on `ReleaseDown`; the dev and failed-probe rows assert the refused lease.
- F2, card 8: `Install` re-runs `Decide` under the lock, with `TestInstall` rows for a higher serial already held and for a refused serial.
- F4, card 2: `internal/lymrelease/testmain_test.go`.
- F5, card 9: the lifecycle of `ReleaseDown` across connections and verdicts, with a reconnect row.
- F6, card 9: `receiveChunk` appends on the mux's reader.
- F7, card 10: `internal/hubevents/doc.go` moves to Edit.
- F8, card 9: the wait is bounded by `EndRole`'s grace.
- F9, card 8: step 4's skip compares the manifest and signature bytes.
- F10, cards 2, 8 and 12: the write order, `ReleaseSerial` and `TestWriteRelease`.
- F11, card 9: `internal/farmlisten/doc.go` moves to Edit.
- F12, card 6: `PATTERN-cli-cobra`'s quarrycli line.
- F13, cards 2, 5 and 6: `docs/overview.md`.
- F14, card 1: `lymdirs` doc and comment move to Edit.

## Self-check

- fix-consistency 1, MEDIUM, an end signals the probe child, which reads as a failed probe: fixed.
  Card 8 gains `ErrProbeInterrupted`, which records nothing, and card 9's sentence rests on it.
- fix-consistency 2, LOW, `internal/reportcli/digest.go` lists the important kinds: fixed in card 10.
- fix-consistency 3, LOW, a cleared `ReleaseDown` not said to write the record: fixed in card 9.
- fix-consistency 4, LOW, card 1's ImpactSummary stale: fixed.
- fix-claims 1, MEDIUM, same as fix-consistency 1: fixed with it.
- fix-claims 2, LOW, `Decide` checks refused before dev while the seeding rule checks dev first: fixed, `Decide` checks dev first (D6).
- fix-affected-set 1 and 2, LOW, `internal/gatecli/farmdoc.go`'s help text: fixed in card 9.
- fix-affected-set 3, LOW, `internal/githubclient/doc.go`'s credential directory section: fixed in card 1.
- fix-affected-set 4, LOW, the overview's `machinecli` tree line: fixed in card 5.
- fix-proposal 1, LOW, F10's proposal loses the serial floor: fixed, as F10's disposition states.

## Disputed

None.

## Deferred

None.

## Rulings

- F3. The ruling asks that card 11 drop its container paragraph, that the operator run D2's container check later,
  and that the change description name the command and image.
  Carried out: card 11's paragraph is replaced by a short one that has the commit body, which the change description carries,
  name the image (`buildpack-deps:bullseye-scm`) and the command, and say the check has not been run.
  The image and command are my choice and have not been run, since Neve has no container tool.
  No flag to the parent was needed.
