# Tent: Bolt board commits and records pulls through the broker

`tent-bolt-git-via-broker` · Task · enhancement, fabric, board · draft

Depends on: [`tent-records-git-via-broker`](design-tent-records-git-via-broker.md), [`board-render-commits-at-write`](design-board-render-commits-at-write.md)

## Seen

A tented session writes the records store's git far beyond its own-branch commits (scope call on tent-records-git-via-broker, 2026-12-15):
Bolt board commits from about 45 callers outside `fabricengine` (boardengine, loomcli, driftengine, configcli, hubevents, batten, beam, tender, weaver, webster and more),
and every verb that fetches or pulls the records store (`Bolt.Pull`, `PullThenCommitWritten`, `PullWeft`, boltreplay and realign) writes refs and objects.

## Idea

Extend the broker's records request with Bolt board commits of paths and Bolt and records pulls, with host-side rules,
a `fabricengine` seam that takes the broker route inside a tent, and host-side locking that cannot deadlock with the board and records write locks the tented verb holds.