```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix's changed text agrees with its sibling decisions, criteria and cross-references.

1. **MEDIUM: D15, "The first deploy of the new build and `lym peer join` therefore restart a peer service that has recorded no build (D7)."**
   - Summary: in a pair joined over SSH alone, the far machine's peer service is never restarted.
   - Evidence: the same decision says "The operator installs the new `lym` on both machines and runs `lym peer join --ssh` once." That join runs on one machine only. On the far machine the only command is D5's `lym peer admit <machine>`, and neither D5 nor D15 has it restart anything. By D15's own words, a service whose machine got the build "by hand would keep running today's build". The far side then has no key proof, and the later sentence "the peer service starts it anew once it holds no run" also fails there.
   - The new Review bullet ("the deploy tool and `lym peer join` restart…") has the same gap.

2. **MEDIUM: D3, "A key counts as recorded once a connection has proved it. Until then the next answer from that node replaces it."**
   - Summary: read literally, this makes the keys of peers approved today, and keys traded over SSH, replaceable by an unproven answer.
   - Evidence: D15 keeps today's approved peers together with their trusted orch mail. No build before this one proves a key, so none of their keys has been "proved" at the upgrade. Another process on such a peer's node could answer first with a new key. That contradicts the new Bound, "Neither can take a known peer's entry", and D3's "A new key under a known name is never taken by itself".
   - D5's keys come through the operator's login, and D5 says "A changed key or host key is refused until the operator runs the join again".
   - The rule needs limiting to keys learned from a tailnet answer.

3. **MEDIUM: D15, "The new build writes this role into the record once, at its first read of a record with approved peers and no role."**
   - Summary: once the role is written, nothing in the record tells a derived role from a joined one, but sibling rules depend on that difference.
   - Evidence: D15 still says "It learns no new peer by itself until the operator runs `lym peer join`, which needs no role flags there", and "That first `lym peer join`, run with no role flags, gives this result". Both conditions used to be readable from the missing role. After the first read they are not, so the machine would start learning peers unasked, or the first-join result would never trigger.
   - The text needs to say the written role is marked as derived until a join.

No other disagreement found in the changed text.

Further tool calls: none.
