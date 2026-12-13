```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set (F1–F6).

Unchecked sets: none.

**LOW:** the exited-process refusal is documented as unconditional, but the code cannot make it on every kernel.
- Changed text:
  - `internal/farmlisten/doc.go`, "Gate calls": "The listener reads the connecting process with SO_PEERCRED and holds it by its SO_PEERPIDFD, and a lease request of a process that has exited is refused."
  - `pattern/PATTERN-gate-farm.md`, first "Tented gate calls" bullet: "holds it by its SO_PEERPIDFD and refuses one that has exited".
- Evidence: the fix's own comment on `readPeer` in `internal/farmlisten/peer_linux.go` says "A kernel that hands out no SO_PEERPIDFD leaves the peer with no pidfd, and its exit cannot be told." In that case `gone()` returns `p.reaped`, which is false, so the listener judges the peer by its pid as before. A clause in each doc saying "where the kernel hands out a pidfd" would make both true.

Otherwise the change set agrees with what it touches:
- `pattern/PATTERN-closed-area.md:26` already says `RefuseHubDaemonFromSession` refuses the farm listener, and the `runFarmListen` guard matches it.
- The only production wiring of `PeerWorktree` is `internal/gatecli/farm.go`, and no other doc repeats the dropped "with the way forward" contract for it.

Tool calls:
- grep for `SO_PEERCRED`, `SO_PEERPIDFD` and "connecting process": my context lacked the other docs that describe the peer read.
- grep for the `RefuseHubDaemon*` docs and `docs/overview.md`: my context lacked the docs that list the listener's tent refusals.
- grep for `PeerWorktree` and `Placer`: my context lacked the other references to that contract.
