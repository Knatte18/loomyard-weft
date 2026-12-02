```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix change set for consistency with its surroundings.

**Findings**

1. **MEDIUM** — `internal/farmlisten/socket_test.go:95`, `internal/farmlisten/state_test.go:34` and `internal/farmlisten/relay_test.go:43` hardcode "protocol 4".
   - `ProtocolVersion` is now 5, so the refusal text names "protocol 5", and these three assertions fail.
   - The expected strings are `"protocol 4"` (the socket test's refusal check and its error message "protocols 1 and 4"), `"…this lym protocol 4"` and `"this listener protocol 4"`.
   - The fixer's gate ran only `./internal/gatecli` and `./internal/farmwire`, so this was not caught. The review's claim that "tests read the constant" does not hold for these strings.
   - The tests would have to be changed to "protocol 5", or better, to build the expected text from `farmwire.ProtocolVersion`.

2. **LOW** — `_lym/landing/summary.md` (Design decisions) and the `GuardKill` doc comment at `internal/gateslot/runlog.go:165`.
   - Both still say a farm server of an older build sends a kill without the new fields.
   - The bump now makes a farm of the older protocol refuse the run, as the `AFarmOfAnEarlierProtocol` and `AnotherProtocol` rows show, so such a farm sends no kill at all.
   - The claim is stale, and the review said to drop it if the bump makes that farm unreachable.
   - I did not verify whether an older farm can still reach a run.

**Calls made**
1. `grep` for `ProtocolVersion` and "protocol 4/5" across `internal` and `docs`. The fixer's context had no search for hardcoded version numbers.
2. `sed` and `grep` on the three `farmlisten` test files, to confirm the hardcoded strings and see which tests read the constant. They were not in the fixer's context.

I created no throwaway repositories.
