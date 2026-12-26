---
round: 2
focus:
  - "Disk root clean-up beside runs (lymnet/farmserve/diskroot.go, rootkeeping.go, trim.go): can a full clean-up, an `empty` or `off` order, a hub's move to RAM or a live trim remove a file that a run granted before or during the removal uses, including a cache file Go has not re-marked and a Python wheel that a kept marker lists?"
  - "Marking a grant's dependencies (lymnet/farmserve/language.go, golang.go, python.go, node.go, dependencies.go): is every file the cache holds of a wanted dependency marked used, also when part of that dependency is reported missing, and can any name a peer sends make the farm server panic or reach a path outside the cache?"
  - "Lock order and grant cost (lymnet/farmserve/rootkeeping.go, diskroot.go, peerroot.go): does any lock a disk grant takes stay held across a walk or removal of a peer's files, and is any new lock order between the scheduler, the root and its `uses` lock free of deadlock?"
  - "What stays on disk (lymnet/farmserve/peerroot.go, buildstore.go, diskroot.go, prune.go): after a run ends, after `lym peer disk-root empty` given during a run, after a peer is revoked or dropped, and after a server restart, is everything gone that the decision record and docs/gate-farm.md say goes, including directories without write permission and separate run identities?"
  - "A peer whose caches cannot be listed (lymnet/farmserve/diskroot.go): do the trim and the clean-up still work for the other peers, and does the recorded size still count that peer's bytes?"
  - "Storage choice and what is said about it (lymnet/farmserve/connection.go, internal/gatecli/farmattempt.go): which root does a queued request get when the operator turns disk off while it waits, and is each fallback to RAM, older hub or older farm included, reported with its right cause?"
  - "Text against code (lymnet/netdirs/farmnames.go, internal/lymdirs/dirs.go, lymnet/farmserve, lymnet/peerengine, internal/peercli/cli.go, docs/gate-farm.md): do comments, help texts and docs say correctly which root holds which files and when they are removed?"
---

Each entry names an area of the diff and the question to settle there.
