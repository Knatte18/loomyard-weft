```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fix carried out (F2 as proposed, F1 apart from the directory it removes the record from).

- **LOW:** the changed text is the assertion added to `TestAsker` in `internal/orchroute/asker_integration_test.go`. Following F1's preference for an existing test leaves the file header incomplete.
  - The header still reads "proves Asker over a real hub: ..." and does not mention the `FixedStrandName` missing-shortname refusal that the file now tests.
  - `TestAsker` is also named for `Asker` alone, so someone looking for that refusal's test would not find it from either. One header line would close this.

F2 holds. `orchReceiver` calls the seam only when `!hasStrand` (`internal/orchcli/start.go:264-268`), and `cli.go:332` wires the seam to `FixedStrandName`. The new summary bullet's account of `StrandOf` matches `walk.go`.

F1 holds otherwise. The moved assertion is no looser than the one the row had at the review base, and no new top-level test was added.

No throwaway repository was created.

Tool calls (1):
- `grep` of `orchReceiver` and `fixedOrchStrandName` in `internal/orchcli`: my context lacked `start.go`, and the F2 bullet's "reached only when reed lists no orch strand" rests on it.
