---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed way forward, running `lym reed tent-socket-probe` by hand, cannot be carried out: the verb takes its --connect and --bind flags from the check and prints nothing when run bare. The error instead says to fix what the wrapped tenter output names. The rest of the proposal, an error of its own for a refusal of the second start and the checkOf wording, is as proposed."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

# Fixer-report, round 1

## Changes

- **F1** (`7b0e23c00`): `internal/shuttleengine/tenterreach_test.go` carries `//go:build !windows`. The in-body Windows skip and the `runtime` import are gone.
- **F2** (`3352f0cf2` and its comment fix): `tenting.SocketProbeReport` returns `(string, error)`. A bind error is skipped only when it matches `fs.ErrPermission`, `syscall.EROFS`, `fs.ErrNotExist` or `syscall.ENOTDIR`. Any other error is returned naming the directory. `reedcli/socketprobe.go` returns it from `RunE`. `TestConfinement_CheckSockets` binds in a directory whose path passes the unix socket limit and expects an error matching `ErrRefused` that names it; on Linux the over-long path gives an error that is not one of the four skipped kinds, so the test sees it.
  - Red-checked: with the bind loop skipping every error, `TestConfinement_CheckSockets` ran in tier1 and failed at `sockets_test.go:95` with `error = <nil>`. The code is restored and `git diff` was empty.
- **F3** (`ab58bfc69`, `42dfc6333`, fixed differently, see the frontmatter): `checkStart` returns an error of its own, wrapping the refusal and naming `stopped`, for an `ErrRefused` from the socket check; its way forward is to fix what the wrapped tenter output names. `checkOf` says "the start's program exited %d". The `checkStart` doc comment states the new error.
- **F4** (`9bc66100f`, `68ed63d80` and a comment fix): the `shuttleengine` package doc names the identity, broker, tmux, reed and creel directories, describes the second start from inside tenter, says a revival and a code run outside a tent are refused the same way and that one inside a tent makes no check, and extends the restart paragraph with a reachable socket.
- **F5** (`03925078f`, `9933d144e` and a comment fix): `removeStrandLocked` no longer deletes identity records; `Removed.guids` gives the GUIDs. `RemoveStrand` deletes them after its successful save in both paths. `AddStrandUnless` deletes the reclaimed holders' records after the add's save, with `reclaimDeadNameLocked` returning their GUIDs. `ReplaceStrand` deletes the old strand's records when the add's own save or the tail's save succeeded. The doc comments and `reedengine/doc.go` say so. `TestStrandIdentityRecords` now removes a strand through `removeStrandLocked` with no save and expects its record kept.
  - Red-checked: with `removeStrandLocked` deleting the records again, `TestStrandIdentityRecords` ran in tier0 and failed at `identity_test.go:130` with `none; want it kept`. The code is restored and `git diff` was empty.
- **F6**: `_lym/landing/summary.md` reads `**Blast radius:** tenting`; `lym loom validate-description` answers ok. It is not committed, since the record under `_lym` belongs to the loop.

Gate: tier0 for `tenting`, `shuttleengine`, `reedengine` and `reedcli` passed (failed 0), and tier1 for `TestConfinement_CheckSockets` passed. `lym loom lint-comments` answers ok.

## Self-check

- fix-proposal, MEDIUM: the F3 way forward names a verb an operator cannot run by hand. Fixed as the finding proposed: the way forward now says to fix what the tenter output names. The approve hint for a config gone stale between the two starts is not restored, since the first start already passed the same config.
- fix-proposal, LOW: a user state path over the unix socket limit makes every check start fail in the probe, with no grant to narrow. Disputed, ground `every fix worse`: any change that tolerates an over-long path restores the silent pass F2 removes (`internal/tenting/sockets.go`, `SocketProbeReport`); the error names the directory.
- fix-proposal, LOW: the package doc omitted reed's socket directory from the canary directories. Fixed (`68ed63d80`).
- fix-code-correctness, LOW: no test pinned F5's ordering. Fixed with the `TestStrandIdentityRecords` addition above, red-checked.
- fix-code-consistency: no findings.

## Disputed

- Self-check LOW from fix-proposal on an over-long user state path: ground `every fix worse`, as above. Evidence: `internal/tenting/sockets.go` (`SocketProbeReport`, `isClosedDirectory`).

## Deferred

Nothing deferred.

## Rulings

No ruling reached this round.
