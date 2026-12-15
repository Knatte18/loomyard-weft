```yaml
lens: fix-code-consistency
outcome: reported
```

Lens fix-code-consistency: checked whether sibling callers, docs and cross-references still agree with the fix. I found no unfixed twins, but two comments are now slightly stale.

**Findings**

1. **LOW** — `internal/gatecli/farmdoc.go:91`, "It does so once one farm machine's record keeps its SSH destination."
   - The summary no longer matches F1's rule. A record now counts only while it keeps a destination and lists a paired hub.
   - The sentence at line 15 was updated, but this twin was not. `farmssh.go:710` ("records its SSH destination") and `farmcore/listener.go:43` and `:50` have the same stale wording.

2. **LOW** — `internal/gatecli/farmmachine.go:171`, the new refusal text.
   - It reuses "records its SSH destination" and adds "and %s cannot be read". That reads correctly.
   - With no readable record at all, a record that exists but lists no hub gives the plain "no farm machine ... records its SSH destination" refusal. That is consistent with F1.

**Sets checked**

- **F1, readers of `record.SSH`:** the only reader is `pairedFarmDestination` (`farmmachine.go:162`). The two `hubview` and `viewcli` hits are unrelated fields. Callers are `pair.go:206` and `farmssh.go:721`, and both go through that one function. The set is covered.
- **F2, per-hub key wording:** no other doc or doc comment still describes per-hub key authorization. `docs/gate-farm.md:13` and `:135` say "the hub's key", which is the root-removal and trust framing, not the per-hub record.
- **F4, join stamp and lock:** the only user of the stamp outside `joinFarmInBackground` is the test at `farmrun_integration_linux_test.go:542`. It writes the stamp directly and does not call the lock path, so it is unaffected. `joinFarmInBackground` has one caller, `run.go:235`.
- **F5, unreadable records:** `pairedFarmDestination` is the only consumer. The new test covers the refusal that names the path.

**Tool calls**
1. A grep for `.SSH` readers, the per-hub key wording and the join stamp, lock and function users. My context did not hold those search results.
2. A grep for `MachinePaired` and the "records its SSH destination" wording. My context did not hold the `farmcore` or `farmssh` comment sites.

No throwaway repositories were created.
