```yaml
lens: fix-proposal
outcome: reported
```

Fork task: challenge the reviewer's proposals that the fixer carried out (lens fix-proposal).

Findings:

1. **MEDIUM**, F3, as fixed with option (a). Changed text: D3's stamp-time bullet ("`Claude.RecordEdit` stamps each edit record from that variable…"), D4's "hook stamps, edit-record stamps and the runner's clock share one time base", the Scope Out line and the D3 `tier0` criterion.
   - Summary: the proposal adds a production change whose only reader never runs over replay. The reviewer recommended (a) because (b) "leaves the edit-loop watch untested over replay", but (a) leaves it just as untested.
   - Evidence: `watchEditLoops` returns at once when `run.runner.notifier == nil` (`internal/shuttleengine/editloop.go:151`). Only the production wirings call `SetNotifier` (`internal/loomcli/wiring.go:728` and the burler, webster and batten wirings). D1's replay world builds its own `shuttleengine.Runner`, and no decision has it set a notifier.
   - So the `RecordEdit` stamp change and its criterion buy no tested behaviour. Either D1 also has the world's runner set a notifier, or (b) holds with less production change.

2. **MEDIUM**, F5. Changed text: the Constraints sentence "holds any string value of the config directory's credentials file … matches each such value … over every recorded byte".
   - Summary: matching every string value of the credentials file makes the refusal fire on values that are not secret and recur on every take.
   - Case: Claude's credentials file holds short, non-secret string values beside the tokens, such as the subscription type (`"max"`/`"pro"`), the rate-limit tier and the scope strings (`"user:inference"`…).
   - Matched raw over tmux answers, transcripts and payloads, a value like `max` or `pro` can appear in screen text, flags or the model choice. The recording is then refused on every take.
   - The way forward the sentence gives ("a secret that recurs on every take comes from the fixture or a missing binding, which is fixed") cannot clear that refusal.
   - The match set needs narrowing to the token-bearing fields, or a minimum length or entropy bound, and the decision must say which.

3. **LOW**, F1. Changed text: "Bound: an agent write under `.lym/` outside those output files is neither recorded nor refused."
   - Summary: the stated bound is narrower than what the proposal's git view drops.
   - Evidence: the comparison reads only tracked files and untracked files git does not ignore. So an agent write to any gitignored path, not only under `.lym/`, is neither recorded nor refused. One example is a build artifact or a file a `.gitignore` names that a gate then reads.
   - The bound should name ignored paths in general.

4. **LOW**, F2. Changed text: D2's "each named by a sequence number, so concurrent hooks never interleave and keep their order".
   - Summary: the record does not say where the capture step's sequence number comes from. The capture step is a shell hook command, and concurrent hook runs, such as parallel tool calls' PostToolUse hooks, race on any counter a shell command keeps.
   - "keep their order" is then unbacked for exactly the concurrent case the sentence names. The record needs an atomic source, such as an exclusive create retried on the next number, or a bound stating that concurrent hooks take an arbitrary order.

Checked and holding: F4's `Finalize` row matches the queue file, which uses `loomshed.NameFinalize` at `internal/loomcli/finalize_queue_integration_test.go:245` and `:1850`.

Tool calls:
- One grep of `finalize_queue_integration_test.go` for the row names, and of `internal` for `SetNotifier(` callers. My context lacked which row the queue rows run and whether any runner outside production sets a notifier.
