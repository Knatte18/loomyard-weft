---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The parent-orch record is judged from files, not through noticesReachDriversParent: orchcli.ParentOrchRecorded probes orch liveness through reed, which starts tmux processes. When the file walk picks a held orch above the one it starts at, where a probing walk could differ, the marker reads as out of step."
  - id: F3
    disposition: fixed-differently
    reason: "The episode set is named unreadableChildDriving and its message speaks of the driving child, not the parent locks, since after F1 the failing read can also be the marker or the orch record."
  - id: F5
    disposition: fixed-differently
    reason: "The proposed reason text omits the case F1 added: a watched marker that is out of date also keeps the probe passes. The reason names all three cases."
  - id: F6
    disposition: fixed
---

## Changes

- **F1** (`a629840c8`, `8489aa7bd`):
  - `childDriving` also reports false while the batten-watched marker is out of step, judged by `battenWatchedInStep` in `internal/battencli/notices.go`.
  - The function is in `notices.go` because `wire.go` is at its file-length cap.
  - `orchcli.ParentOrchHeld` answers the recorded state from files, and `orchroute.holdsOrchStrand` is exported as `HoldsStrand` for it.
  - The unverified fact: `ParentOrchRecorded` walks with `orchroute.Live`, which calls reed's status, so it can start processes.
  - The change description at `_lym/landing/summary.md` now states the marker condition; `lym loom validate-description` passes.
  - Red-check: `TestDobbyRuns_ReadsWhatAParkedRunsSlotRestsOn` (new `unsynced` row) failed with the marker check replaced by `return true, nil`; that row read `childDriving: true`.
  - The `settled == false` branch has no test and was not red-checked.
- **F3** (`a629840c8`): a failed `childDriving` read warns once per episode and leaves the flag false, without failing the listing. No test added.
- **F6** (`a629840c8`): the comment opens with "reports whether" and lists the marker condition, as does `internal/dobbyengine/doc.go`.
- **F5** (`1c4372410`): the running arm's wait reason in `internal/battenshed/innerrun.go` is extended.

Each commit's gate (`lym gate test --tier 1 --guards` over the changed packages) passed.

## Self-check

- fix-code-correctness, LOW (a dead held orch up the beam chain reads as in step): fixed, `8489aa7bd`.
- fix-code-consistency, LOW (`notices.go` file header omits the marker check): fixed, `8489aa7bd`.
- fix-proposal, LOW ("starts no process" is not unconditional): fixed, `8489aa7bd` and the change description; the claim is now that no reed server is asked. The worktree listing can still run git on the ref-storage fallback in `fabricengine.List`.

The lens reports were saved after the first edits answering these findings, not before judging them; their text is the forks' own.

## Disputed

None.

## Deferred

None.

## Rulings

None.
