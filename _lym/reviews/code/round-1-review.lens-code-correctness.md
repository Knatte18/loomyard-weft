```yaml
lens: code-correctness
outcome: reported
```

Fork task: code-correctness lens. I traced each changed function and branch with one concrete input. Two findings.

**Cases run**
- `scheduler.leaseSlots`, pool 0 (empty, missing or unreadable policy), request.Slots 2, cap 2 → returns 0. **Wrong**: see F1.
- `scheduler.resize(0, peerShare{})` with one request queued: the request is clipped to 0 and changed is true, so grant runs. In grantHeads, `0 > free 0` is false and `withinCapLocked` gives 0+0 ≤ 2. The request is granted with 0 slots and no slot numbers. **Wrong**: F1.
- `resize(2, {a,2})`, queue holding a's request under cap 1: the share is replaced, the count recomputed, then granted. Correct.
- `resize` to a smaller pool with holders over it: granted runs keep their slots and free goes ≤ 0, so nothing new is granted. Correct.
- `resize` with an unchanged pool and the zero share: changed is false and no grant runs. Correct.
- `report(peer)` after the pool shrinks below other peers' holdings: pool 2, peer A holds 3, peer C asks. Slots = 2−3 = −1, and `queueReport` then takes `min(−1, cap 1)` = −1. **Wrong**: F2.
- `report("")`: Pool = s.slots. Correct.
- `admit` for an approved peer: resizes to `policy.Pool()` and updates that peer's queued shares. For a refused peer it gets the zero share, which changes only the pool. It never runs under `c.mu`; I checked `beginProvision` at connection.go:465, `requestLease` and `queueLease`. Correct.
- `readPolicy` on a read error: warns and returns the zero Policy, so the pool is 0 (feeds F1).
- `dial.serve` Hello with no policy file: pool 0, so Hello.Slots is 0. Placement treats that as no slot until the first queue report. Correct.
- `serveStored` start: the scheduler is sized from the policy. Correct.
- `Policy.Pool` with caps {0, 3} → 4; `Record.Pool` sums `record.Peers` only, and revoked peers are kept apart in `Revoked`. Correct.
- `answerHandoff` given an old-build handoff with Slots 5 and the same handshake version: it joins. Another version drains. Correct.
- `serveOptions` given `-slots 3`: the flag is parsed and ignored, and the probe mode goes through the same parser. Correct.
- `startEntryServer`: no `-slots` passed. Correct.
- `sameAdmission` when only the pool changed: returns false, so a report is sent. Correct.
- `yamlengine.MoveKeys` / `MoveBetween` with an old key mapped to "": a null or non-null value is dropped, and since nothing lands, movedTo is the untouched `to`. Correct.
- `configsync.moveAcrossModules` Drop entry where the old and new file are both gate.yaml: MoveBetween returns `to` unchanged, `bytes.Equal` holds, and the dropped document in pending is not overwritten. A file holding only `farm.slots` becomes the sparse header on a base layer and is removed elsewhere. A second run moves nothing. Correct.
- `CrossMove.Leaves` Drop, on an absent area: empty table. On a parse error: the error propagates. Correct.
- `configreg` `crossMoveTable` / `Move` on `{gate: {farm: {slots: 4, enabled: true}}}`: farm.slots is dropped and the line is said. `RetiredModules` is unaffected because the Key is not empty. Correct.
- `gateslot.decodeConfig` with a machine file holding `farm.slots: -1`: the decode is not strict (no KnownFields), so the config loads. Correct.
- `warnRetiredFarmSlots`: with no machine file, `len(files) < 2` returns. `slots:` set to null has Kind Scalar and warns. A malformed farm returns silently, and `ValidateMachine` refuses it elsewhere. It warns once per file per process. The unset it names reaches a retired key on the machine layer: `HasMachineLayer` holds and `Unset` removes keys the template lacks. Correct.
- `peercli.runApprove`, cap 5 on 4 threads: pool 5 > 4, so the note is given. With `slots < 1` it refuses before the record is touched. A re-approve without `--offer` reaches the same result block. Correct.
- `gatecli` `startFarmOverSSH` with a connected farm: no start. `handFarmPairing`: a handoff with no Slots. `farmroute.Farm` before the first report: Pool = Hello slots. Correct.

**Findings**

F1. Severity MEDIUM, class design. Location: `lymnet/farmserve/scheduler.go`, `leaseSlots` / `resize`.
- A pool of 0 clips a queued request to 0 slots, and the scheduler grants it holding no slot. If the policy reads as approved again by the time `answerLease` re-admits, the run proceeds outside the pool.
- When it happens: any connection's admit or recheck reads a missing or unreadable policy, or one approving no peer (for example a revoke-all followed by a re-approve), while a request waits. Its runs then exceed the farm's slots.
- Evidence:
  - `leaseSlots` sets `slots = pool` (0), then takes `min(0, cap)`. The new code is at scheduler.go:121–130 in the diff.
  - `grantHeads` checks `s.queue[next].slots > free` (0 > 0 is false).
  - `withinCapLocked` checks `peerSlots + 0 <= cap`.
  - `peers.go` `readPolicy` returns the zero Policy on error.
  - `admit` resizes before judging (peers.go:61–69).
  - `answerLease` re-checks only `peerSlots > share.slots` (connection.go ~625–633).
- Fix: floor a request's count at 1 in `leaseSlots`, for example `max(min(...), 1)`, so on an empty pool it waits instead of being granted with no slots.

F2. Severity LOW, class design. Location: `lymnet/farmserve/scheduler.go`, `report(peer)`, and `peers.go`, `queueReport`.
- Once the pool shrinks below the slots other peers hold, a peer's reported Slots goes negative; before this diff the pool was fixed, so that could not happen.
- The hub's chooser checks only `report.Slots == 0`, and `newSlotQueue(max(slots, 1))` reads a negative count as one free slot. `farmHasFreeSlots` can then report a free slot and `farmWait` a zero wait, so runs are placed on a farm that has none free.
- Evidence: scheduler.go `report` (`slots -= held.slots` for other peers' holders), peers.go `queueReport` (`min(report.Slots, share.slots)`), internal/gateslot/chooser.go:300, 355 and 461.
- Fix: clamp the peer's slot count at 0 in `report`.

**Tool calls**
1. Read connection.go 450–480, to check whether `admit` in `beginProvision` runs under `c.mu`; also grepped gateslot for KnownFields and configengine's loaders for retired-key handling, to see whether a machine file holding `farm.slots` decodes. My context lacked both.
2. Grepped the consumers of the queue report's Slots in gateslot, gatecli and farmlisten, and read `runApprove`'s head in peercli/verbs.go. I needed what reads a negative Slots and the approve path's early returns.
3. Read gateslot/chooser.go 292–375 and `newSlotQueue`, to see how a negative or zero report.Slots is handled.

I created no throwaway repositories.
