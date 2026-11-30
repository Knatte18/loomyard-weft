---
dispositions:
  - id: F1
    disposition: ruling
    reason: "The parent ruled option 2: no farmkit; the namespace start goes into lymbin, whose os/exec bound widens. Carried out, except the Edit lines for TestEnforcement_TestkitInvariant and internal/testkit/doc.go, which are redundant and were flagged to the parent."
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
    disposition: fixed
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
    disposition: fixed-differently
    reason: "The size assertion cannot live in card 8's TestDecodePairing, since MaxFrameBytes is created by card 9, which comes after card 8. Card 8 names the bound as the constant MaxChunkBytes (32 KiB), and card 9's TestConn asserts that a full chunk encodes under MaxFrameBytes and that Send accepts it."
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
---

# Plan round 1 — fixer report

`lym loom validate-plan` reports `ok: true` after every change below.

## Changes

- **F2** (card 12): `StartFarm` starts each process in a new session (`SysProcAttr.Setsid`) with stdin a pipe.
  The process has no controlling terminal, so its `/dev/tty` open fails at once and the key wait is skipped.
  Card 13's exit-3 row and card 16's start-script rows are named as relying on this.
  The key wait stays for a start from the shortcut's window.
- **F3** (card 11, overview, card 13):
  - A redial after a lost connection waits out the rest of one second since the previous dial's start, through `After`.
  - `Options` gains the `Now` the floor reads.
  - The backoff-reset row is restated, and a new `TestRun` row covers a handshake followed by an immediate close.
  - The overview's Shared Decision becomes "a lost connection redials within a second", and card 13's reconnect sentence matches it.
- **F4** (card 16): the install program writes `start-<hub>` and does not run it.
  `renderPairCommand` pipes the install program, then creates the shortcut, then runs the shortcut's exact target.
  `TestRenderPairCommand` asserts that order.
  `TestStartScriptInstallsAndStartsTheServer` runs the install program, then runs `bash <dir>/start-<hub>` through `lymbin.StartFarm` as the target's run.
- **F5** (cards 8, 16, 11):
  - Card 8 adds `HandshakeVersion`, carried by `Pairing` and `Handoff`, while `Hello` carries `ProtocolVersion`.
  - `DecodePairing` refuses a missing or non-positive version and returns any other version.
  - `TestDecodePairing` gains a row in which a higher version decodes.
  - Card 16 fills the pairing from `HandshakeVersion` and lists it under Uses.
  - Self-check follow-up: card 11's `Run` refuses a pairing of another handshake version, with a `TestRun` row for it, since this part has no drain. Card 11 lists `HandshakeVersion` under Uses.
- **F6** (card 5): the scripted `ProcessCap` returns a literal line.
  The scripted `MemoryGuard` returns `GuardKill` values with literal lines declared in `tierrun_test.go` and writes each line to the request's stderr.
  The two staying tests reference none of the moved helpers, and the guards' own printing stays covered by `TestMemoryGuard`.
- **F7** (card 15): `runFarmListen` fills the host-name seam with `machinename.Hostname`, which is added under Uses. The validator admits it.
- **F8** (card 5): `GuardKill` has the exported fields `Line` and `SlicePressure`.
- **F9** (card 11): a held lock with no readable pid file returns `ErrRunning` naming the lock file, with the same way forward. A `TestRun` row covers it.
- **F10** (card 16): `runFarmPair` looks up the `lymfarm` before `ensureFarmToken`. The missing-`lymfarm` row sets `gate.farm.enabled` first and asserts that no token file was written.
- **F11** (cards 13, 16): the listener records `Options.Addr` exactly as given. `held` is that string equal to the written `gate.farm.listen`, with a live pid.
- **F12** (card 16): `pair` refuses outside every hub with `listen`'s way forward, and a `TestFarmPair` row covers it.
- **F13** (cards 8, 9): fixed differently; the reason is in the frontmatter.
- **F14** (card 13): **Extends:** gains `cmd/lym#unboundedWaitFiles` and `pattern/PATTERN-daemon-wakeups.md`.
  The accept loop is named as living in `internal/farmlisten/accept.go`, blocking on accept with no timed wake and spawning nothing.
- **F15** (card 6): `TestStrayLine` is tier0, calls `strayFilesLine` inside `gaterun` with the three line rows, and runs no git.
  `TestRunTierStrayFiles` and `TestRunGreenAwareFailsATierThatLeavesAStrayFile` are named as covering `StrayLine` and the folded check.
- **Validator** (card 13): the validator flagged card 13's missing `ImpactSummary:` field, and the field was added.

## Self-check

- fix-consistency, MEDIUM: card 11's "at least 1 s separates the starts of two dials" contradicted the in-pass dialling of the next candidate. Fixed as proposed: the floor now holds only between a lost connection's dial and the redial after it.
- fix-consistency, LOW: card 11's backoff-reset row left its recorded waits clock-dependent. Fixed as proposed: every `TestRun` row injects a `Now` that does not advance, and the row names the 1 s floor wait and then the 1 s backoff.
- fix-consistency, LOW: card 12's Edit list lacks two targets the decision record's added entry names. Disputed, every fix worse: adding them plans edits with nothing to change, since `internal/testkit/enforcement_test.go:63` and `internal/testkit/doc.go:9` already admit lymbin. Flagged to the parent under F1's ruling.
- fix-proposal, MEDIUM: F5 left this part's server storing a pairing of another handshake version. Fixed as proposed: card 11 refuses it, with a `TestRun` row.
- fix-claims: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

- **F1:** the parent ruled option 2.
  There is no `farmkit`; the namespace start of a built `lymfarm` or its start script goes into `lymbin`, whose `os/exec` bound widens to the `go build` of `./cmd/lymfarm` and that start.
  Card 12 drops farmkit and adds the edits of `PATTERN-test-isolation.md` and the `TestEnforcement_TestkitInvariant` and `internal/testkit/doc.go` edits.
  - **Done:**
    - Card 12's Create holds `lymbin#InstallFarm` and `lymbin#StartFarm` in place of farmkit's two functions.
    - Card 12 edits `lymbin.go`'s package comment, `pattern/PATTERN-test-isolation.md` and `PATTERN.md`. The validator required the fenced overview line in `PATTERN.md`.
    - The overview's PATTERN changes gains the test-isolation bullet copied from the decision record.
    - Cards 13, 15 and 16 and the overview's scope decision name `lymbin.InstallFarm` and `lymbin.StartFarm`.
    - Card 16's install program runs with `bash` from the test, outside the namespace, since it starts no server and the ruling bounds `StartFarm` to `lymfarm` or its start script.
  - **Left undone as redundant:** the Edit lines for `internal/testkit#TestEnforcement_TestkitInvariant` and `internal/testkit/doc.go`.
    The scan already exempts `lymbin` from the `os/exec` ban (`internal/testkit/enforcement_test.go:63`).
    `internal/testkit/doc.go:9` already names lymbin as exempt and leaves its bound to its own package doc.
    Card 12 says so.
  - **Parent told:** yes, once, with `lym creel post --parent`.
