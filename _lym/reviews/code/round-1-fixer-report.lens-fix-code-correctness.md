```yaml
lens: fix-code-correctness
outcome: reported
```

Task: a correctness check of the code the fix changed (`fix-code-correctness` lens).

1. **BLOCKING**: `internal/farmlisten/accept.go`, the new `h.opts.Peer != "" && farm.Peer != h.opts.Peer` turn-away. A farm server of an earlier build can no longer be upgraded by a hub with a chosen peer.
   - Its `Hello` has no `peer_name`, and an older running server also drops the pairing's new `farm` field. So `farm.Peer` is `""` and the listener closes it before `hold`.
   - Release offers and pushes, and provisioning, only happen on a held farm (`h.provision` and `h.control` run after `hold`).
   - A farm that holds a release runs the installed or previous release at a start and fetches nothing (`docs/gate-farm.md`, "While the farm holds a release"). It therefore never gets the new build from this hub.
   - `Unchosen` is not shown by `lym gate status`, and `DownReason` says "no farm is connected", with a way forward that cannot help.
   - Before the fix, the listener held such a farm and could push it the release.

2. **MEDIUM**: `internal/farmserve/connection.go#answerLease`, the `share.slots < answer.Slots` re-queue. A lowered cap still lets a queued request start a new lease over the cap.
   - The scheduler's queued entry keeps the old `share`, and `withinCapLocked` checks against it.
   - Example: cap 4, the peer holds 3 slots, a 1-slot request is queued, and the cap drops to 1. When it is granted, `3+1 <= 4` passes and `answer.Slots` (1) is not below the new cap (1). The peer then holds 4 slots under a cap of 1.
   - The added `TheCapLowered` row only covers a single request larger than the new cap, so it passes with this defect in place.

3. **MEDIUM**: `internal/gatecli/farmpeer.go#otherPeerLine`, the first way forward cannot be carried out.
   - The line is reached only when `--ssh` is not the chosen destination. A uniquely matching approved farm-user entry would already have been chosen first, so here `--ssh` usually matches no approved peer.
   - Putting "the peer of `<asked>`" first in `gate.farm.peers` then changes nothing until that machine is approved on both sides. The line does not say so.
   - Only the "pass `--ssh <chosen destination>`" alternative works as written.

I made no tool calls and created no throwaway repositories.
