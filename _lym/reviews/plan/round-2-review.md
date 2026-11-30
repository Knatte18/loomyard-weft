---
verdict: BLOCKING
findings:
  - id: F16
    severity: BLOCKING
    class: design
    location: _lym/plan/11-farmserve-serve.md:38
    summary: "A candidate that accepts the dial and then fails the handshake ends the pass on a failed proof, so later candidates are never dialled, and a handshake that fails any other way has no rule; the overview's Shared Decision gives such a pass no backoff, while card 11 gives a failed proof one."
    fix: "In card 11's Intent (lines 37-43), state this pass rule. A pass dials each candidate in turn. A candidate that refuses the dial, or connects and then fails farmwire.Handshake for any reason (ErrProof, logged without the token; a silence timeout; end of stream), is closed, and the pass goes on to the next candidate. The pass ends at the first completed handshake. A pass in which no candidate completes one waits Backoff, 1 s doubling to 30 s, and a completed handshake resets it. The 1 s floor between dial starts stays for the redial after a lost connection. In the dial.go sentence, replace `while no candidate answers` with `while no candidate completes a handshake`. Add two TestRun rows: the first candidate's caller end answers with another token and the second completes, so the second reads the Hello in the same pass and no wait is recorded; the only candidate closes during the handshake on two passes, and the injected After records 1 s then 2 s. In 00-overview.md's Shared Decision `a lost connection redials within a second`, replace the clause about a pass that connects to none with: only a pass in which no candidate completes the handshake waits the 1 s to 30 s backoff."
  - id: F17
    severity: BLOCKING
    class: consistency
    location: _lym/plan/06-gaterun-prebuild-stray.md:44
    summary: "The broken site is card 7 (07-gatecli-executor-seam.md:19): it reroutes execution.runListed, the one production caller of gatecli's runTier, through the executor, so runTier stays in tierrun.go with only tests calling it, the tests card 6 keeps covering through it among them. This breaks PATTERN-test-only-code."
    fix: "In card 7: remove `internal/gatecli#execution.runListed` from Edit. At line 19, replace the clause about runListed's empty-scope run with: execution.runListed's empty-scope run runs no command, so it keeps calling runTier, which stays that run's production path. Drop the runListed row of TestExecutionRunsTheAttemptThroughTheExecutor, so the test drives runGreenAware alone. In the ImpactSummary, say one execution method routes through the seam. Card 6 needs no change. `lym loom validate-plan --overlay` with this Edit list reports no blocking finding."
  - id: F18
    severity: BLOCKING
    class: consistency
    location: _lym/plan/09-farmwire-conn.md:17
    summary: "No card calls farmwire's Mux.Register from production code (the listener and the server only serve the connection), so only TestMux reaches it, which breaks PATTERN-test-only-code."
    fix: "Add `cmd/lym#testOnlyCodeAllowed` under a new Edit label on card 9. State in its Intent that the list gains the entry `internal/farmwire.Mux.Register`, with a reason naming farm-tier-run as the part that adds the first production caller and removes the entry. The var's comment admits such a temporary entry for a fabric-core chain part only, so the card also widens that sentence to cover this chain. Say in the ImpactSummary that one temporary dead-code allowlist entry is added. `lym loom validate-plan --overlay` with that Edit line reports no blocking finding. Unverified until the code exists: that the guard's analysis reaches Register by no other route, since an entry matching no unreachable function fails the guard. If the parent does not accept an allowlist entry, the other way is to leave Register and run routing to farm-tier-run, which needs a recorded change to this part's run-id multiplexing."
prior:
  - id: F1
    status: resolved
    answer: "Settled by the added entry `Added after Discussion (parent, 2026-11-30): The farm test start lives in lymbin, whose os/exec bound widens to lymfarm`. Card 12 now puts the start into lymbin, creates no farmkit and edits PATTERN-test-isolation.md."
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
    answer: "Accepted as done differently: card 8 names MaxChunkBytes, and card 9's TestConn asserts a full chunk encodes under the frame cap."
  - id: F14
    status: resolved
  - id: F15
    status: resolved
---

### [BLOCKING] A failed handshake can shut out every later candidate, and its backoff is undefined

**Location:** `_lym/plan/11-farmserve-serve.md:38`

**Issue:** Card 11 runs the handshake on "the first that connects" and counts a failed proof as a failed pass.
Each new pass starts at the first candidate again.
A first candidate that always accepts and fails the proof, such as a reused LAN address with another listener on that port, therefore keeps the farm from ever dialling the rest, against D3's every candidate in turn.

A handshake that ends in end of stream or a silence timeout is neither "connects to no candidate", a failed proof nor a lost connection with a completed handshake, so no rule says what follows.
The overview's Shared Decision says only a pass that connects to none waits the backoff.
Read that way, a peer that accepts and closes is redialled once a second for ever, against `PATTERN-daemon-wakeups`' backoff while idle.
It also contradicts card 11's failed-proof rule.
No planned `TestRun` row has a second candidate behind a failing one, or a handshake that fails other than on the proof.

On the other paths the bounds hold: a connection that ends right after its handshake waits out the 1 s floor, and the closes-at-once row reaches it.

### [BLOCKING] Card 7 leaves `runTier` with test callers only

**Location:** `_lym/plan/06-gaterun-prebuild-stray.md:44` (fix site `_lym/plan/07-gatecli-executor-seam.md:19`)

**Issue:** The only non-test call of `runTier` is `internal/gatecli/run.go:648`, in `runListed`'s empty-scope branch.
Card 7 makes that branch call the executor with its own `untrackedBeforeRun` listing, and `localExecutor.attempt` calls `runTierChecked`.
`runTier` then remains in `tierrun.go`, reached only from `_test.go` files.
`PATTERN-test-only-code` forbids that, and its guard runs on the `upkeep` key alone, so no gate of this task catches it.

Conflict between rules: card 7 is not a changed file, and an incremental round places a new finding on a changed one.
The constraint rule requires every PATTERN violation to be recorded, and it wins.
The finding is located at card 6's changed line that names `runTier` as the surface its tests keep using.

### [BLOCKING] `Mux.Register` has no production caller

**Location:** `_lym/plan/09-farmwire-conn.md:17`

**Issue:** Card 13's listener holds the connection through a `Mux` until it ends, card 11's server serves it, and cards 15 and 16 take no runs.
Only `TestMux` calls `Register`, since run routing has its first caller in farm-tier-run.
`PATTERN-test-only-code` admits a function a later card calls, not one a later task calls, and no card adds an allowlist entry.

Conflict between rules: card 9 is a changed file but this handle is not a changed hunk.
The constraint rule wins here too.

## Rejected

Focus questions that turned up no defect:

- Test support: putting `BuildFarm`, `InstallFarm` and `StartFarm` in `lymbin` meets the declared `PATTERN-test-isolation` text, and `internal/testkit/enforcement_test.go` already admits `lymbin`'s `os/exec`.
- Controlling terminal: `StartFarm`'s new session leaves no controlling terminal, so the exit-3 row, the exit-2 row and the start-script rows do not block on the key wait.
- Versions: `Pairing` and `Handoff` carry `HandshakeVersion`, `Hello` carries `ProtocolVersion`, and the decoder returns another version, which leaves D2's drain open to a later part.
- Pair command: install, shortcut and run are in D2's order, the three refusals have rows, and each precedes the first file write. Only the missing-`lymfarm` row asserts that no token was written.
- Moved tests: I found no identifier the staying `gatecli` tests use that cards 4 to 6 leave unaccounted for, and the tier choices stand.

Seen but below an incremental round's BLOCKING bar, so not raised as findings:

- Card 5: `RunCommand` words the carried-cap kill with `CarriedCapKillLine`, which needs `sessionCapKey`, but neither `Command` nor `Guards` is given a field for it.
- Card 16: `startFarmListener` does not wait for the detached listener to write its state. `pair` can answer ok for a listener that never bound, and `TestFarmPair`'s live-listener and second-pair rows race the listener's start.
- Cards 11, 12 and 15: no card says that the `lymfarm` main or `runFarmListen` passes `DefaultTiming` or `DefaultBackoff`, and card 11 gives a zero `Backoff` no meaning.
- Card 8: the direction labels of `SessionKeys` are not required to differ from the role labels of `Proof`. Equal labels would put the session keys on the wire as the proofs, and `TestProof` does not assert that they differ.
- Card 12: `StartFarm` is Linux-only, but no card names a Linux-only file for it or for the tests that call it. Importing `internal/logger` into `lymbin.go` itself would also leave that file's entry in `cmd/lym/spawnobservability_test.go` stale.
- Cards 12 and 14: card 12 says the install step builds with `-trimpath`, but card 14's `buildCommand` passes none.
- Card 14: it names no `.exe` suffix for the installed `lymfarm` on Windows, which card 10's `ResolveFarmBinary` expects.
- Card 6: the new tier0 `TestStrayLine` states no time estimate.
- Card 12 and the added lymbin entry: the entry also lists `TestEnforcement_TestkitInvariant` and `internal/testkit/doc.go` under Edit. Card 12 drops both. I read both files and neither states a bound that changes, but the record holds no entry for the drop.
