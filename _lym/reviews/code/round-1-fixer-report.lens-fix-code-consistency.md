```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1/F2 fix agrees with its surroundings and covers every member of each finding's set.

Sets left unchecked: none.

no findings

- F1 (wording that describes the keep-warm cap): the one stale comment is rewritten. It agrees with the stamp line below it and with the `brokerLoadedCap`, `brokerCallWindow` and `loadedCapFor` comments. No doc or `PATTERN` hit in the search describes this test constant.
- F2 (tests sharing `brokerCallWindow`): the only `newBrokerHub` callers are the broker, git-shim and merge-task tests, and commit `08769adaa` has a `Loosened-Check:` trailer for each.

Tool calls:
- One grep over `internal`, `docs` and `pattern` for `newBrokerHub`, the tented-call helpers and keep-warm cap wording. My context had only the narrower search on the constant names, which could not show every test that shares the window or prose elsewhere about the cap.
