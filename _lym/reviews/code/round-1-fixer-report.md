---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "Run defers a plain call of the held release, set only while pushUntilLevel runs. The proposed recover() and re-panic is left out: a deferred call runs while the panic unwinds, and the panic reaches the recover in spawnOrHost without being caught and raised again."
  - id: F6
    disposition: disputed
    ground: premise false
    rebuttal: "A hosted pusher started after the binary swap does not exit at its first check. NewDeps builds a new selfexec watcher for every pusher, and the watcher records as its start identity the file at the executable's path at that moment, which after the deploy's rename is the new binary. Only a pusher already running at the swap exits, and the next start of its target runs on the dobby's old image and pushes."
    evidence:
      - internal/runpusher/run.go:202
      - internal/selfexec/selfexec.go:51
      - internal/selfexec/selfexec.go:60
      - tools/deploy/main.go:228
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

## Changes

- F2: `_lym/landing/summary.md` `## Merge danger` now reads door `one-way`, blast radius `pushes`.
  `lym loom validate-description` passes.
- F3: `TestPusher_SeamsOverAHubWithOnePair` gains `HostedGateHoldsTheBoardAloneUnderAHubPause`.
  It writes a hub pause entry with `pauserecord.Update`, the helper the review left unverified.
  It checks that the board's carried gate is covered and the pair's is not.
  It then runs `runPusherInProcess` for the board and checks that the ledger entry reads as held by the pause.
  The test count of `internal/loomcli` is raised with `lym gate baseline raise`.
  Red-checked twice in tier1, and both breaks were restored:
  - with `ExemptAll` fed `false` for every target, it failed with `covered under a hub pause: board false, pair false`;
  - with the board's `PauseHolds` override removed, it failed with `board entry declined = ""`.
- F5: `internal/runpusher/run.go` `Run` frees the lock when a pass panics.
  No test added: the case has not broken before and loses no data.
- F7: `internal/runpusher/doc.go` and the header of `start.go` cover a hosted start.
- F8: `internal/boardengine/doc.go` covers a board write made in the dobby.
- F9: the rescue alarm sentence is back in the pusher help.
  The verify gate then found the help at 2026 bytes against a cap of 2000, in `TestCLIForm_EveryCommand` of `cmd/lym`.
  The help's sentence on the dobby running the pusher in its own process is removed;
  the `internal/loomcli` package doc states it.
- F10: the docs of `runPusherInProcess` and `pusherNetworkContext` say the board's gate is only read.
- `_lym/landing/summary.md` `## Tests` names the new subtest.

The fixes of one round were gated together, then committed per finding.
After the help repair, the guard gate over `internal/loomcli` passed.
Tier1 over `cmd/lym` and `internal/loomcli` ran 2678 tests with no failure.
That run still exited 1 on a cost budget finding: `cmd/lym` CPU seconds 48.4, where its baseline allows 28.3.
The finding says this branch lacks `9d3c5cab299dff1b7f3f5da33907b7a12ae657ad`, the parent's landing that set the baseline.
Its way forward is to merge the parent branch and re-run.
The parent was not merged and no baseline was raised, so this is open if the verify gate reports it.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM, `pusherNetworkContext` doc contradicts the reworded board sentence: fixed as proposed.
- fix-code-consistency, LOW, `start.go` header still says a detached process: fixed as proposed.
- fix-code-consistency, LOW, `## Tests` omits the new subtest: fixed as proposed, merged with the same fix-proposal finding.
- fix-proposal, MEDIUM, the F3 subtest drives nothing of `runPusherInProcess`: fixed as proposed, by the board run and its red check.
- fix-proposal, LOW, "The spawn is detached" in `runpusher/doc.go` had no antecedent: fixed as proposed.
- fix-proposal, LOW, `## Tests` omits the new subtest: fixed as proposed, merged above.

## Disputed

- F6, premise false: see the frontmatter entry.
  The change description's sentence that a hosted pusher exits once it reads the binary as replaced holds for a running one, so it is unchanged.

## Deferred

## Handed to the parent

## Rulings
