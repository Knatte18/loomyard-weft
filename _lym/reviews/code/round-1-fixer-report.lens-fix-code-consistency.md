```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set agrees with its sibling callers, tests and docs, and covers every member of each finding's set.

**Sets left unchecked:** F2 only: which tests reach `envkit`'s replaying helper. I hit the tool-call cap.

1. **LOW** — `internal/gatecli/guardscan.go#recordingTests` (F2): tests that replay through a helper in another package's non-test file are still missed.
   - `internal/testkit/envkit/envkit.go:183` (`replayedSessions`) calls `tmuxrec.IdleSession`. A test that reaches it imports no recording kit and calls no helper of its own package's test files, so the scan skips it.
   - The unchanged sentence in `stepsdoc.go`, "So a change that leaves a recording stale fails a targeted call that asks for the guards", claims more than the code does for that route.
   - Unverified: which tests reach `replayedSessions`, and whether a stale idle-session recording would fail them.

2. **LOW** — the F6 twin, `internal/gatecli/tiers.go#planTierRuns` doc comment: it still names only the `--card` tag-tier vet runs.
   - It reads "For a --card scope under the go scoper, it adds one vet run per tier of sc.tagTiers…".
   - The function also appends a tier0 vet run over `sc.importers` for card, `own` and `--guards`-beside-targets scopes. F6 corrected the `vetStep` field comment for this same staleness, but not this one.

No other disagreement found in the callers of `unrunEditedTestLines`, `recordingTests` or `tierTestsCall`, or in the farm docs, `docs/overview.md` or the two doc edits for F1.

Outside F1's set: `internal/testkit/lymbin/tenter_linux.go:84` ("tenter refuses while the setting dev.tty.legacy_tiocsti is on") and the "refuses an unprivileged network namespace" skips are also not matched by `missingCapabilitySkip`.

No throwaway repositories created.

Tool calls (the last six of the context):
- `git grep` for capability skip messages: the skip sites across tests were not in context.
- `git grep` for recording-kit importers and uses: only the list of importing test files was in context.
- `git grep` over docs: failed on a pathspec error.
- `git grep` for callers: failed on the same error.
- `git grep` for `envkit`, docs and callers: output was too large to show.
- The same search, narrowed: the `envkit` helper, the doc mentions and the callers were not in context.
