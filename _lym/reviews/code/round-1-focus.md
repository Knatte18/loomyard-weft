---
round: 1
focus:
  - "Trace every caller of `InnerRunDeps.Spawn`, not only the mustSpawn path in `internal/battenshed/innerrun.go`: the awaiting arm's resume and `innerrun_binaryrestep.go`. For each, settle what a refusal wrapping `ErrChildDriverStarting` does to the row, the decision-acted marker, the attempt counts and the spawn confirmation, and whether a late driver there still meets the board entry's expectation that batten does not stay failed. Check which states can reach the handshake refusal on each of those paths."
  - "Follow the early `Yield` after a late-driver refusal across later passes: the first spawn with no status yet against a respawn, the memory record, the skipped per-Call checks (marker cleanup, state observation, notices, pause and owner steps), and what `lym batten status` shows meanwhile. Settle whether any state is left stale or inconsistent."
  - "Settle what a respawn does while an earlier slow driver is alive and holds no lock: what the second bootstrap does to the driver strand, driver log and status file, which refusal or success it returns when one driver loses the lock race, and how that interacts with `respawnCap` and its reset on status or progress writes. Check the change description's claims on bounded stacking, and the `Call` doc comment's statements about idempotence and a second driver, against that behaviour."
  - "Check that the text describing the handshake refusal and the spawn's error contract agrees with the new behaviour: the `Call` doc comment's disposition table, the `Spawn` field comment, package docs in `internal/loomcli` and `internal/battenshed`, `docs/overview.md`, and the new refusal message's way forward, for both `lym loom start` and `lym loom resume`."
  - "Check the `## Merge danger` section against the diff: the door call and the one-word blast radius, given that the diff changes a `lym loom start` envelope and message that readers other than batten may consume."
---

Seed focus from the board entry and the committed range.
The decision record holds the board entry alone, so it is the measuring stick.
