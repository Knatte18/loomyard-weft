```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F1–F3 fix change set for agreement with its surroundings (lens fix-code-consistency).

Sets left unchecked: none. F1, F2 and F3 were each searched.

Findings:

1. LOW. Changed text: the F1 rewording in `internal/shuttleengine/wait.go:98` and `internal/shuttleengine/template.yaml:3`, and its missed sibling `internal/shuttleengine/startup_test.go:540` and `:543`.
   - Summary: the test's docstring and its `testtiming:keep` line still state the gap rule without the exception for a caret move.
   - Evidence: both say "at most one play per dismissal gap". `dismissStartupGate` (`internal/shuttleengine/paneinputs.go:90`) now holds only a confirmation with no move since the last one, so a move and the Enter after it can both play inside one gap. The `everyProbe` row in the same test also attempts a play at every probe when the send fails.
   - Weight: the never-clears rows script only confirmations, so the phrase holds for the successful plays they pin. It is stale only as a general statement.

No other disagreement found:
- F1: a search for the gap's descriptions outside `docs/research` and `docs/benchmarks` found no other text saying every dismissal is spaced.
- F2: no other test scripts a trust sequence of more than one key. No user of `failKey` or `twice` from the removed row remains.
- F3: the `sent`/`wantSent` names left in `run_test.go` and `waiting_test.go` belong to other methods. The only caller of `AcceptStartupGate` outside the package's tests already says `accepted`.

Tool calls (3):
1. `git grep` for gap and spacing wording across the tree: my context held only a narrower search of `internal`, `docs` and `cmd`.
2. `git grep -w` for `keyTimesReed`, `failKey`, `twice`, `wantSent` and `AcceptStartupGate`: my context did not show their users after the edits.
3. `git grep` for scripted trust sequences, and for "gap" in the package's `doc.go`, `engine.go` and `run.go`: my context did not list the other tests that script multi-key sequences.

I created no throwaway repositories.
