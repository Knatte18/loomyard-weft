```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals carried out as proposed (F1, F2, F3, F4, F6; F5 was fixed differently).

no findings

- **F1:** the three rows match `readChecklistDriveWait`, and each failed under a mutation in the parent's runs. The 2h5m30s offset keeps the rendered elapsed time stable.
- **F2:** the new claim holds. `internal/shedverbs/status.go` merges the status extras and sets `core["waiting"]` from the Waiting hook only when that hook returns text, which happens only for a running run.
- **F3:** four tries of up to 30s each, plus pauses of 30s, 1m and 2m, make 5m30s.
- **F4:** the test fails if the push lock link is dropped, as the red-check showed. By reading the chain, it would also fail if the two lock links were swapped.
- **F6:** the new source list agrees with the hook chain.

Outside this lens and not changed by the fix: `contracts/specs/loom-status-spec.md` says `waiting` is absent in any state other than `running`, while `loomStatusExtras` sets it for a live driver's network wait on a halted run.

Tool calls:
- `grep` of `internal/shedverbs/status.go`: needed to check how status merges the extras' `waiting` key with the hook's, which my context did not show.
