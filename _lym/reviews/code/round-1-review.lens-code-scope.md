```yaml
lens: code-scope
outcome: reported
```

**Task:** code-scope lens, tracing the diff to the record's decisions and added entries through the plan cards.

**Per change → decision**

| Change | Card → decision |
|---|---|
| Hub workspace layout and stale-file rules to core; `WorkspaceFolder` to layout | 1 → D2, D6, D7 |
| Workspace builder seam, vscode cut, IDE builder, `cmd/lym` install, add failure hook removed, tests moved to `ideengine`, beamcli drops `t.Parallel` | 2 → D13; entries "Prime settings failure", "Workspace file assertions", "Process-installed seams" |
| Clone, seam and run-record tests drop imports above fabric; `fabrickit` recorder; `fabriccli` seam test; `RunsRootRelForTest` | 3 → D12 |
| Exclude-line and name-set rules | 4 → D2, D6 |
| Junction, scratch-link and unwire rules | 5 → D2, D6 |
| Pair-branch flow | 6 → D2, D3, D6 |
| Add pre-flight rules | 7 → D2, D6 |
| Add flow, inverse list, run-path seam, `shedrun` cut, PATTERN-shed-driver | 8 → D2, D3, D4, D13 |
| Checkout flow and `CheckoutPaths` | 9 → D2, D3, D4 |
| Clone rules | 10 → D2, D6 |
| Clone flow, teardown as inverse, uncontained-write allowlist | 11 → D3, D4 (allowlist forced) |
| Binary seams test | 12 → D13 |
| `TestResolveEffectiveShortname` deleted | none (finding 3) |
| `readCheckoutState` loses its `relate … to …` error | none (finding 4) |
| Merge `987bf7e01` | parent merge, no subject |

**Per decision → changes**

| Decision | Built by |
|---|---|
| D2 | cards 1, 4–11 |
| D3 | 6, 8, 9, 11 |
| D4 | 8, 9, 11, including the tier1 rollback |
| D5 | binds all cards; behaviour checks belong to other lenses |
| D6 | core tables and seam tests of cards 1, 2, 4–11 |
| D7 | 1, 2 |
| D9 | only this part's concern files change |
| D11 | core types follow it, except one local name (finding 2) |
| D12 | 3; the other files card 3 names are left to part 7 by the plan |
| D13 | 2, 8, 12 |
| Added: push-retry waits for the chain | board only, no code due |
| Added: hubforge, boardkit, envkit keep import sets | holds, none changed |
| Added: secret-path fact | not this part |
| Added: process-installed seams | 2 |
| Added: the restructure cuts fabric's test code | **not built** (finding 1) |
| Added: prime settings order and text | 2 |
| Added: workspace file assertions in `ideengine` | 2 |

**Findings**

1. **BLOCKING, scope.** Location: `internal/fabriccore` tests, `internal/ideengine/workspacefile_integration_test.go`.
   - The added entry "The restructure cuts fabric's test code" and its acceptance criterion are not met: this part's test code grows.
   - `git diff --numstat` over the range, on test files and testkit, gives +3479 / -2078, net **+1401**.
   - Per package: `fabricengine` -1431, `fabriccore` +1625, `ideengine` +823, `fabriccli` +198, `testkit` +138, `cmd/lym` +47.
   - Counting only `fabricengine`, `fabriccore`, `fabriccli` and `testkit`, the net is still +530.
   - Some of the growth is the same rule tested twice in tier0. `clonerules_test.go` and `cloneflow_test.go` both pin the existing-hub refusal texts (`CompletedHub`/`WholeHubStands`, `HubHoldingWork`/`HubWithWorkStands`, `HubAStoppedCloneLeft`/`HalfBuiltHubStands`).
   - `TestCloneFlow` also lists the underivable-name snapshots twice, once as flow rows and once as cause rows.
   - Evidence: the numstat run in the inherited context; diff pieces 008 and the `cloneflow_test.go` part of it.

2. **LOW, consistency.** Location: `internal/fabriccore/add.go:284-290`.
   - `AddRule` names the core's action list `plan` (`plan, wired := addActions(facts)`).
   - D11 and its acceptance criterion say code never calls the core's output a "plan", since "plan" is the glossary's term for the Plan row's cards.
   - Evidence: grep of `internal/fabriccore/add.go`, lines 284, 289 and 290.

3. **MEDIUM, scope.** Location: `internal/fabricengine/shortnamebinding_test.go`.
   - `TestResolveEffectiveShortname` is deleted whole, along with `resolveEffectiveShortname`.
   - Card 10 says this table "keeps only its invalid supplied-value row, since the validation stays the engine's". Card 11's Delete list names only `TestCloneHub_DiscardWorkWithoutResetIsRefused`.
   - Commit `c2820a1d1` names `TestCloneFlow`'s `InvalidShortnameAheadOfADifferingRecord` row as the holder. That row feeds a made-up `ShortnameErr` and pins only the order, not that the engine validates a supplied `--shortname` (`cloneflow.go` `validateShortname`).
   - No `fabricengine` or `fabriccli` test supplies a shortname that breaks the grammar.
   - Evidence: diff piece 022 (deleted table); plan cards 10 and 11; commit log; the inherited grep of shortname tests.

4. **NIT, scope.** Location: `internal/fabricengine/checkoutstate.go` and `internal/fabriccore/checkout.go` `CheckoutPaths`.
   - Card 9 says `readCheckoutState` "keeps its reads and errors and calls it".
   - The diff drops the `fabricengine: relate %s to %s: %w` error and discards `filepath.Rel`'s error inside `CheckoutPaths`.
   - The path is practically unreachable.
   - Evidence: diff piece 014 (`checkoutstate.go` hunk); card 9.

**Tool calls**
- One Bash call: grepped added lines for "plan" and checked `resolveEffectiveShortname` is gone. The manifest held the diffs but no search for D11's naming rule.
