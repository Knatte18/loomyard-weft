```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F1–F4) through the fix-proposal lens.

**Findings**

1. **LOW**: `internal/gateslot/runlog.go:165` (the `gateslot.GuardKill` doc) and the `_lym/landing/summary.md` Design decisions bullet, "A farm server of an older build sends a kill without the new fields. Its record entry then holds only `slice_pressure`".
   - The F2 bump makes this claim stale, and a reader would notice.
   - `internal/farmlisten/relay.go:107`, `provision.go:60` and `socket.go:154` all compare `Protocol` to `farmwire.ProtocolVersion`. `socket.go:154` rejects a first message with another protocol, and `relay.go:107` rejects a held farm with another protocol.
   - A farm of protocol 4 is therefore refused or updated, never run. It cannot send a kill without the new fields.
   - The review said to drop the claim only if the bump makes such a farm unreachable. I could not read the full reject-or-update path in `provision.go`, so that part is unverified.
   - If the farm is updated first, the claim is false. If it is refused, the claim is also false.
   - The fixer kept the claim in the doc comment and in the summary. The summary bullet now describes a farm the bump excludes, right beside the sentence about the bump.

2. **No finding on F1, F3 or F4.**
   - F1: cloning `GuardKills` before the fold keeps `append` from writing into copy 1's backing array, so the other copies' records stay untouched.
   - F4: the conversion matches the verdict branch. The `finished` guard is sound, since `result` is zero-valued otherwise.
   - F4: the farm result's printed kill lines are not emitted in the no-verdict branch, unlike the verdict branch. That is outside the finding and was not asked for.
   - F3: the door change is a text-only edit that `lym loom validate-description` accepted.

**Tool calls (1)**
- `grep -rn "ProtocolVersion" internal`: checked who enforces the version, because my context did not show the handshake sites.

No throwaway repositories were created.
