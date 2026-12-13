```yaml
lens: board-scope
outcome: reported
```

Board-scope review of the decision record: the record does not contradict the board. I have one LOW finding.

**Findings**

- **LOW: D1 and the Auto-mode assumptions.** The entry's goal is to expire the archive tags on origin, but as shipped nothing expires. D1 ships `fabric.origin_archive_tag_retention_days` at `0`, so no tag is deleted until the operator or the hub orch sets a value from the prime worktree.
  - Evidence: the entry body says "An expiry of those tags on origin is a larger saving than the board branch's squash." The record's Out scope says "Turning the retention on in this hub: the operator or the hub orch does it from the prime worktree." The record has to leave this to the hub, because a hub-wide config write is the hub's to make, so it is not a scope breach.
  - Fix: a line in `## Open risks` saying the saving waits on the operator's value, so the parent can see that the 181.3 MiB stays on origin until then.

**Goal points of the entry**

| Goal point | Status |
|---|---|
| Expire the `archive/` tags of the records store on origin | Met, by D2 to D4. The expiry ships off (see the finding). |
| Change the PATTERN-pair-remote rule that keeps every tag on origin forever | Met, by the PATTERN changes bullet and the Review criteria. |
| Labels `fabric` and `pattern` | Covered. |

**Entries, peers and parent commits checked**

| Item | Result |
|---|---|
| E3 `bolt-squash-dail-followup-fedcc1` | No conflict. It is about report loss from the board squash; this record states its own report loss under Open risks and does not touch the squash. |
| Board entries T1, T2, T3, T6, T10, T5, B1, E1, E2, E4, R1, R2 | No conflict. None touches archive tags or housekeeping. |
| Peer `pusher-hangs-after-wake` (landing) | No conflict. It changes `pattern/PATTERN-pair-remote.md`, but its decision record has no `## PATTERN changes` section and does not mention archive tags. That is a text-only overlap of the same file, so it is no finding. |
| Peers `piecer-verdict-yaml-unread`, `git-under-tent-freeze`, `farm-socket-peer-checks`, `kwinplace-no-use-followup-7ae50c` | No conflict. `piecer-verdict-yaml-unread` touches `internal/dobbyengine` but different files (`piecer.go`, `doc.go`), which is a text-only overlap. |
| Parent commits | `lym loom peers` lists none. |

**Decision notes**

The board has no `Decision for weft-archive-tag-expiry:` note, and the record has no `Added after Discussion` entries. Every note I wanted to read was reachable.

**Tool calls**

1. `lym loom peers`: lists the peers and parent commits. My context did not hold it.
2. A grep of `pusher-hangs-after-wake`'s decision record for its PATTERN changes and any mention of archive tags or pair-remote: it is the one peer that changes `PATTERN-pair-remote.md`. My context did not hold that record.
