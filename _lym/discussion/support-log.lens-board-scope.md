```yaml
lens: board-scope
outcome: reported
```

Board-scope lens: checked the decision record against the entry's goal points, the P7 member entries, the run's peers and any decision notes.

**Findings**

1. MEDIUM, class `decision`, Open risks and Scope Out (P7 records). The entry's Idea says "Rewrite the P7 records". The record writes a new Sketch on this entry and leaves P7's stored record and its four part entries unchanged. Replacing them is left to the operator under Open risks.
   - Evidence: P7 `closed-area` still carries the stored record titled "Landlock and a seccomp connect supervisor". Its parts `area-creel-identity`, `area-seccomp-core` and `area-host-exits` still carry ABI 8 bodies: SO_PASSCRED/SCM_PIDFD, the connect filter, NEW_LISTENER and the barrier enum.
   - `area-apparmor-barrier` stays on the board with nothing left to build.
   - Question for the parent: does a motif run's Sketch on T2 meet "rewrite the P7 records"? Or should the parent fold this record into P7 with `lym board upsert --record-file` and re-file or drop the parts once it is approved? P7 stays parked either way.
2. LOW, class `scope`, D5 and D8 (creel socket placement). The entry body says other hubs' creel sockets each need a directory holding only that socket, and that a hub added later is reachable only after the area restarts. The record keeps the per-hub directory but grants one creel root above all of them, so later hubs are reachable with no restart.
   - This improves on the study's reading and contradicts nothing the entry rules out. Raised only because it departs from a sentence in the entry body. The support log records it as an auto-pick.

**Goal points of the entry**
- Built on ABI 9 `LANDLOCK_ACCESS_FS_RESOLVE_UNIX` instead of the seccomp connect filter: met (D1, D5).
- Every area machine needs ABI 9, with no seccomp fallback for ABI 8: met (D15, D3's kernel check).
- Cross-hub creel to trusted hubs only, as today, stays required: met (D8). The reading "every hub is reachable, trust governs authority" is an auto-pick.
- The Slack relay across machines stays: met (D12).
- Drop the connect filter and the supervisor's connect decision: met (D1, D4).
- Shrink the creel identity work that existed because `SO_PEERCRED` named the supervisor: met (D8 uses `SO_PEERCRED` plus `SO_PEERPIDFD`).
- Keep the supervisor for the Slack relay, memory caps and host exits: met (D9, D12, D13).
- Raise `lym area start`'s kernel check to ABI 9: met (D3).
- `area-apparmor-barrier` has nothing left to build: met in design (D15). Its removal from the board is deferred to the parent (finding 1).
- Grants are fixed at start and other hubs' creel sockets need their own directory: met, by a different mechanism (finding 2).
- The inside test loses its seccomp half, so decide between a static `clone3` filter and a new test: met (D4 keeps a static filter).
- P7 stays parked until the operator takes it up: met (D14, Open risks).
- Rewrite the P7 records: partly met (finding 1).

**Entries, peers and parent commits checked**
- P7 `closed-area`: the conflict in finding 1. Its parked rule is respected.
- `area-creel-identity`, `area-seccomp-core`, `area-host-exits`, `area-apparmor-barrier`: superseded by this record, not changed by it (finding 1). There is no other design conflict.
- Peer `fabric-core-pull-replay`: it touches `docs/research/platform/landlock-resolve-unix-probe/main.go` through a shared stencil seed line, which is a text-only overlap. No conflict.
- Peers `parked-run-state`, `darn-asks-parent-deferred-428132`, `full-autonomy-dobby-check`, `weaver-selectable-implementer` and `weaver-bench-quality-review`: no conflict.
- The gate-farm entries (P8 and T9 to T40) run their own seccomp filter in the farm runner and are unrelated. No conflict.
- Parent commits: `lym loom peers` lists none.
- Landed commits the record cites (`42dbd22ee` study, `2ed54e596` shellguard rows, `10ae7e112` pane cap, `0b6531658` window placement): consistent with the record.

**Decision notes**
- I searched for a `Decision for closed-area-on-landlock-abi9:` note and found none. None was unreachable.
- The record has no `Added after Discussion` entries of its own. The ones on the old P7 record are folded in, which the support log turn 2 item 11 records.

**Tool calls**
- `lym board find "Decision for closed-area-on-landlock-abi9"` and `lym board find "closed-area"`, in one call: my context held a board list from before the writing. This checked for a decision note posted since and confirmed the full set of closed-area entries.
