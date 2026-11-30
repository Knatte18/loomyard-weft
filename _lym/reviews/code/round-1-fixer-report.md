---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "listen reads the token through the same readFarmToken as pair, in place of the proposed length condition in runFarmListen; the proposed form left two parsers of one file, so the refusal now reads 'holds no farm token' and no longer names the prime"
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed
  - id: F24
    disposition: fixed
  - id: F25
    disposition: fixed
  - id: F26
    disposition: fixed
  - id: F27
    disposition: fixed-differently
    reason: "Run reads the pairing through a pipe that a goroutine copies stdin into and that ctx's end closes, in place of decoding in a goroutine, so no pairing is stored after Run has returned"
  - id: F28
    disposition: fixed
---

All findings are fixed.
The last gate run, `lym gate test --tier 0 --tier 1` on `farmwire`, `farmserve`, `farmlisten`, `gatecli`, `cmd/lymfarm` and `cmd/lym`, passed.
The pasted PowerShell command was not run.

## Changes

- F1: `PATTERN-sole-parsers` lists the stored pairing and the listener's state record.
- F2: `farmwire.WSLAsRoot` is the one spelling of the `wsl` command line.
- F3: the pair test builds the three paths from `lymdirs`.
- F4: the state record holds `token_sha256`, and pair ends a listener serving another token.
- F5: pair waits, up to 30 s, for the started listener to record itself.
  Unverified fact: how long a detached listener takes on a loaded machine was not measured.
- F6: `farmlisten.Held` probes the listener lock, and `liveListener` requires it.
  The new row calls `farmStatus` directly.
  Windows shared-lock probe: read in `gofrs/flock`'s `flock_windows.go`, where `TryRLock` takes a shared lock with fail-immediately; not run on Windows.
- F7, F12: one token reader; the token is created under a lock with an atomic write.
- F13: the kept binary is named by the digest of the copy.
- F14: a stored pairing that cannot be read is warned about and skipped.
- F15: the install program removes the old script, writes `.new` and moves it into place.
- F16: both refusals end with `roleClause`.
- F17, F18, F19, F28: documentation.
- F26: the pid file is removed before the lock is released.
- F27: an ended context ends the pairing read with the context's error.
- F8–F11, F20–F25: test rows and assertions.
  F25: both paths to the carried-cap line, tier and build, have an asserting row.
- Gate repair: comments this round added in `farmlisten`, `farmserve` and `gatecli` wrapped mid-sentence.
  They now break at sentence boundaries.
  Only comments changed, so the red checks below were not repeated.
  The gate run named above was repeated after this repair and passed.

## Red checks

Each test below ran and failed with the covered code broken, and the code was restored.

- `TestEnsureFarmToken`: length check removed; a corrupt file returned a token.
- `TestFarmStatusReadsALiveListenerByItsLock`: lock probe skipped; read live with one farm.
- `TestRenderPairCommand`: Substring offset changed.
- `TestFarmPair`: kept name, candidate port and token-digest comparison broken; each assertion failed.
- `TestFarmListenAuthenticatesTheFarm`: short token accepted, and separately a non-hex token accepted; `listen` ran past the timeout each time.
- `TestStartScriptInstallsAndStartsTheServer`: install program made to write the pid file.
- `TestAKillAtTheCarriedSessionCapFailsTheShellAndIsReported`, both rows: wrong cap key passed.
- `TestDecodePairing/FrameTypeValues`: `FrameRunEnd` renumbered.
- `TestHandshake/AnEndedContextEndsTheHandshake`: another error returned.
- `TestConn/DefaultTiming…`: heartbeat set to 6 s.
- `TestConn/APeriodWithASentFrameEmitsNoHeartbeat`: sent check removed.
- `farmserve` `TestRun`: candidate store removed (stored-list row); empty-list check removed (empty and malformed rows);
  bad file made fatal; redial always waiting; read end closed on cancel (`AnEndedContextEndsTheWaitForThePairing`).
- `farmlisten` `TestRun`: Hello type check removed; state record chmodded 0644.
- `TestServerDialsTheNextCandidateAndFollowsAMovedListener`: exit 1 changed to 4; SIGTERM not caught.

## Self-check

- fix-code-correctness, BLOCKING: an ended context gave `io.ErrClosedPipe` — fixed as proposed, with a regression row.
- fix-consistency, BLOCKING: `time.NewTicker` in `pair.go` broke the daemon-wakeups guard — fixed as proposed (`time.After`).
- fix-consistency, MEDIUM: `gatecli/doc.go` did not state the token restart or the wait — fixed.
- fix-consistency, LOW: `farmlisten/state.go` header stale — fixed.
- fix-consistency, LOW: `farmwire/pairing.go` header stale — fixed.
- fix-proposal, MEDIUM: duplicate of the correctness BLOCKING — fixed with it.
- fix-affected-set, LOW: `runFarmListen` kept its own token parser — fixed.
- fix-affected-set, LOW: the listener state record was not on the sole-parser list — fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
