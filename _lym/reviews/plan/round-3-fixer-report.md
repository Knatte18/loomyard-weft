---
dispositions:
  - id: F32
    disposition: fixed
  - id: F33
    disposition: fixed-differently
    reason: "The proposed `runRelay.cancel` call is not made: ending the listener's read of the client with an error makes `runRelay.start`'s tree function fail, and card 8 already has `start` send `FrameRunCancel` in place of the end, so a second cancel from `runRelay.cancel` would send the farm two cancels for one run id. The unverified fact is false: farmwire's `Send` sets no write deadline (internal/farmwire/conn.go:152-168), so a farm that stops reading while it sends heartbeats blocks every send, the cancel included; card 9 now says the drain never waits on the tree function or the cancel, and the listener's exit closes the connection."
  - id: F34
    disposition: fixed
---

# Round 3 fixer report — plan

## Changes

- **F32** (card 7, `_lym/plan/07-farmserve-runs.md`):
  - The overdue end now waits through `runSession`'s seam field `overdueAfter`, nil meaning `time.After`; `Options.After` stays out of it.
  - The `sleep 600` timeout-flag row sets `overdueAfter` to a wait that never fires and expects its result under a deadline of a minute (the deadline came from the self-check).
  - The 100 MB `freeMB` row and the passing `true` row each carry a timeout and a grace of a minute.
  - The `dialer.serve` row gives the second run a timeout and a grace of ten minutes each and a command that writes the marker and then runs `sleep 600`, keeping the one-minute deadline for the empty `FrameRunEnd`.
  - Not red-checked: these are planned tests that do not exist yet, so the review's unverified point, that the changed rows still fail once the closed-stdin end or the runner's timeout is broken, falls to the implementer.
- **F33** (card 9, `_lym/plan/09-farm-lease-socket.md`), fixed differently:
  - A run whose tree upload has not finished when the drain starts, or that is still uploading during it, counts as not started.
    The listener sends its client the drain as a refusal and ends its read of that client with an error, so the tree function fails and `runRelay.start` sends `FrameRunCancel` (card 8).
    `runRelay.cancel` is not called, since that would send a second cancel.
  - The drain never waits on that tree function or that cancel, because `Send` has no write deadline (internal/farmwire/conn.go:152-168); the listener's exit closes the connection.
  - The bound paragraph is rewritten: no unfinished upload outlives the drain's start, and an upload that ended is bounded by the caller's deadline (card 11), after which the caller releases the lease.
  - `FarmLease.Run` reads the socket while it writes the tree.
    A drain refusal arriving mid-upload closes the socket, and `Run` returns the `*FarmRefusal` rather than the write error the close caused.
  - The `TestSocket` drain row gains a granted client whose tree function blocks until the test releases it.
    It expects the refusal, `FrameRunCancel` on the farm end, and `Run` of the listener returning under a deadline of a minute.
    Not red-checked: the test is planned, not written.
- **F34** (cards 9 and 12):
  - `drainWhen` reads `Draining` from one second, doubling to a named ceiling of eight seconds while it reports false.
  - The new `Options.DrainFiles`, set by `runFarmListen` to `gateslot.ConfigFiles` over `configDirs` plus the token file at `farmTokenPath`, is watched through `fswatch.Watch` on each file's directory, filtered to the files' base names.
    An event returns the wait to one second, never within a second of the previous read.
  - The review's unverified point holds: `fswatch.Watch` watches a directory and reports create, write and rename of entries by base name (internal/fswatch/fswatch.go:36-120), so a file written in place and one replaced by a rename both wake the loop.
    A directory `Watch` refuses leaves the loop on its timer alone.
  - Card 9's `PATTERN-daemon-wakeups.md` bullet says all of this.
    Uses gains `internal/fswatch#Watch`, `internal/gateslot#ConfigFiles`, `internal/gatecli#farmTokenPath` and `internal/gatecli#configDirs`.
  - Card 12's drain wait in `startFarmListener` reads the listener's lock from one second, doubling to eight while the lock stays held, and its bullet says so.

## Self-check

- fix-consistency, LOW: the mid-upload refusal and the `tree` write error leave `Run`'s return ambiguous. Fixed: `Run` returns the `*FarmRefusal` over that write error. Merged with fix-proposal's LOW on the same text.
- fix-consistency, LOW: `drainWhen`'s signature carries no `DrainFiles`. Fixed: the text says `drainWhen` reads `DrainFiles` from the hub's options; the hub holds `opts Options` (internal/farmlisten/accept.go).
- fix-consistency, LOW: Uses lacked `internal/gatecli#configDirs`. Fixed: added.
- fix-consistency, LOW: `runRelay.cancel` plus `start`'s own cancel on tree failure would send two `FrameRunCancel`s. Fixed differently from the original F33 proposal: the `runRelay.cancel` call is dropped, and `start`'s own cancel does the work.
- fix-claims, MEDIUM: "so `runRelay.start`'s tree function returns" overclaims when the farm stops reading. Fixed: the text says the tree function fails at its next read and that the drain waits on neither the tree function nor the cancel.
- fix-claims, LOW: a machine-layer file absent when the listener starts is never watched. Disputed, premise false: `runFarmListen` refuses to start while `gate.farm.listen` is empty (internal/gatecli/farm.go:100), and that key lives on the machine layer (_lym/discussion/decision-record.md:54), so the machine file exists whenever `DrainFiles` is computed. Re-creating it later shows as a create event in its watched directory.
- fix-proposal, MEDIUM: the `sleep 600` row has no deadline once the overdue end never fires. Fixed: it expects its result under a deadline of a minute.
- fix-proposal, LOW: the refusal-versus-tree-error precedence. Merged with the first fix-consistency entry above; fixed.
- fix-affected-set: no findings.

## Disputed

None of the review's findings.
One self-check finding was disputed (fix-claims, LOW), with its evidence under Self-check.

## Deferred

None.

## Rulings

None.
