---
round: 1
focus:
  - "internal/gatecli/pair.go `startFarmListener` and its callers: does a refusal from a narrowed session reach every caller as a start failure that falls back to running tiers on this machine, or does any caller treat it as a hard error, retry, or log it as a fault?"
  - "internal/runpusher/start.go `start`: a narrowed session whose strand name does not parse gets an empty slug from `hubgeom.NarrowedSession`. Does that start no pusher at all, including its own pair's, and is that the intended outcome? Do the dobby's tick and every other `start` caller still start the pushers a narrowed session skips, with no path left that starts none for any process?"
  - "internal/loomcli/peers.go: the narrowed branches in `readPeer` and `readRecord`. Do both verbs (`peers` and `peers show`) refuse or list with the same single reason, and does the narrowed check also hide the caller's own pair or the parent-commit data it can still read? Is any other peer read path (`rows`, `parentCommits`, record reads) left to fail with a raw permission error?"
  - "internal/hubgeom/areaboot.go `RefuseSpawnOutsideArea` after the refactor: is the creel and dobby refusal still raised first, with a way forward as clear as before? Which daemon starts run `RefuseSpawnOutsideArea`, and is any hub-wide daemon start from a session (creel, dobby, farm listener, background pusher, any other detached starter) still unguarded?"
  - "Scope against the board entry under `## Goal`: it offers two ways (start through the supervisor's launcher, or refuse and name the way forward). Does the diff make one coherent choice for each daemon it lists, and does it change anything the entry does not license?"
  - "PATTERN.md `PATTERN-closed-area` line: the diff changes it. Does the text match what the code now enforces, and do the touched doc comments (`hubgeom/doc.go`, `runpusher/doc.go`, `loomcli/peers.go`) name only repository subjects, not the tooling that wrote the change?"
  - "Test economy in internal/hubgeom/areaboot_test.go and internal/runpusher/start_test.go: do the new cases duplicate each other or assert a value computed as the code computes it, and is a behavior that guards a critical path (a narrowed session starting a hub-wide daemon) left with no test that would catch its break, including the farm listener refusal and the peers narrowed branch?"
  - "Commit messages and merge danger: do the commit bodies claim anything the diff does not bear out, and does the change description's door and blast radius cover a changed refusal in a gate call and a changed pusher start condition?"
---

The answer key is the decision record alone: its `## Goal` holds the board entry and no `Added after Discussion` entries were present, so the other sections are empty.
