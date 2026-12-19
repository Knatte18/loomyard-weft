```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the diff's changes to the decision record and back.

**Changes → decision**

| Change | Traces to |
|---|---|
| `cmd/lym/filelength_test.go` `wait.go` ratchet 2153→2127 | D2 (cards 2, 3) |
| `gaterules.go`, `gaterules_test.go`, gate edits in `wait.go` | D2 (card 2) |
| `turnendrule.go` with its test, `expiredTurnEnd` and its doc comment | D2 (card 3) |
| `limitrule.go` with its test, `accountrelaunch.go` | D2 (card 4) |
| claudeengine `slicerule.go` with its test, `batchingnudge.go` | D2 (card 11) |
| codexengine `slicerule.go` with its test, `batchingnudge.go` | D2 (card 16) |
| `sandboxanswer.go` with its test, `sandbox.go`, `sandbox_test.go` | D2, D5 (card 17) |
| root wrapper moves into `fakes_test.go`, `bareEngine`, hiders | D4, F1 (card 1) |
| new `fakeReed` hooks and queues replacing five wrappers | D4 (card 9) |
| `flow_test.go` | D5 (cards 5–8) |
| root test deletions and row folds | D6, deletion-by-report entry (card 9) |
| claudeengine `lines_test.go` | D4 (card 10) |
| widened claudeengine Prepare test | D5 (card 12) |
| claudeengine hook table, three files deleted, `!windows` constraint | D5 (card 13) |
| claudeengine test cuts, `settings-golden.json` deleted | D6, deletion-by-report entry (card 14) |
| codexengine `fixture_test.go` | D4 (card 15) |
| codexengine Prepare flow | D5 (card 18) |
| codexengine hook table, two files deleted | D5 (card 19) |
| codexengine test cuts | D6, deletion-by-report entry (card 20) |
| `shuttle-reed.md` rows | D8, forced by the moves |

No change is unrequested. Production edits are all rule extractions.

**Decisions → changes**

| Decision | Built by |
|---|---|
| D1 | The cuts in all three packages; `bashlookup` untouched |
| D2 | The six new rule files. The families marked "folds only" or "stays" have no production edit |
| D3 | `completionsignal_enforcement_test.go` is unedited |
| D4 | The three rigs; partial in the root package (finding 2) |
| D5 | Flows and tables; one deviation (finding 3) |
| D6 | The three cut commits |
| D7 | Figures in commit `92c7af0ce`, stale at HEAD (finding 1). No `_lym/landing/summary.md` exists |
| D8 | `shuttle-reed.md` |
| Added: deletion by report | Cards 9, 14, 20. I did not check whether each candidate still listed after a cut is rightly kept |
| Added: F1 and F2 | `bareEngine` hiders; the `--no-carry` measuring call |
| Added: tier tags and scratch file | Commit evidence; `docs/benchmarks/test-redundancy.md` is unchanged |

**Findings**

1. **MEDIUM, scope.** `internal/shuttleengine/limitrule_test.go:1-13`: D7's after figures predate the last change to the four packages.
   - The measuring call started 20:14:16 (commit `92c7af0ce`).
   - `bc50b9672`, committed 20:23:55, then added 8 net lines to this file, so the stated `shuttleengine` 32620 test lines is not HEAD's figure.
   - The `tier1` figures are also from before that commit. Card 20 step 7 says any later change makes the figures stale and the call is repeated.
   - The same commit message calls them "integration-tier" counts where D7 asks for `tier1`.

2. **LOW, scope.** `internal/shuttleengine/fakes_test.go` (`failingPartEngine`, `undismissableEngine`, `twoKeyEngine`, `dialogReed`): D4 is only partly built.
   - D4 says the wrappers "fold into the standing `fakeReed` and `fakeEngine`, set by options for scripted data such as panes, events and failures".
   - Card 9 step 4 says to fold each moved wrapper that adds only scripted data.
   - Only the flaky-status, Enter-hook, pausing, status-hook and record-seen wrappers were folded.
   - These four add no capability, only a scripted failure, dismissal or pane, so commit `0eb4d2ee5`'s "The wrappers that remain script behavior of their own" does not justify them under D4.

3. **LOW, design.** `internal/shuttleengine/flow_test.go:141,150`: the session flow writes the unexported `fx.Runner.paneCwd` mid-flow and takes its expected audit workdir from that field. D5 says a flow drives what the package exports and never asserts an unexported field.

**Tool calls**
1. Grep for unread test helpers and stray builders: the manifest held diffs, not the surviving files. It found no unread helper.
2. `git show bc50b9672`: the manifest had its message but not its diff.
3. Cards 10 and 15, `styledBox` sites and a fixture-name scan: the two rig cards were not in the manifest. The fixture scan was malformed (options after `--`), so I drew nothing from it.

No throwaway repository was created.
