# Support log — test-cut-cli-misc

## Interview

### Turn 1 — exploration (autonomous, no operator)

- Read the board entry, the `test-cut` project, `test-growth-guard`, `lym loom peers`, the model commits and `pattern/PATTERN-test-speed.md`; no `Decision for test-cut-cli-misc:` note exists.
- Five explore subagents mapped the six packages; `internal/orchengine` and `internal/orchcli` shared one.
  Findings that shaped the design:
  - `cmd/lym` is about 940 production lines and about 11.8k test lines, nearly all repository guards.
    A first citation count (103 of 113 named in a doc) was wrong: its grep searched `cmd/lym` itself and the measurement data under `docs/`.
    With those left out, 14 of its tests are named in `pattern/`, `contracts/` or a `doc.go`.
  - `internal/driftengine` is mostly pure and table-tested already; `TestDriftVerify` holds 66 subtests, and the two `tier1` files repeat the same process cases.
  - `lymnet/farmserve` calls `lymnet/farmcore` for admission alone; its lease, update, provision, RAM root, probe and own-user decisions are proven through spawned servers.
    The network module's test main prints no cost line.
  - `internal/orchengine` has 143 `tier0` tests, most of them one-case variants of the watcher's trigger and compaction matrix.
  - `internal/orchcli` and `internal/beamcli` have no shared `tier1` rig; each `tier1` file builds its own hub, and most prove a decision over read facts.
- Read peer records `test-cut-shuttle` and `test-growth-guard` to keep the method and figures aligned; `test-cut-shuttle`, `test-cut-dobby-batten` and `test-cut-reed` edit `cmd/lym` guard files.
- Checked which tests durable docs cite: `lymnet/farmserve`'s farm and release tests and `internal/beamcli`'s autonomy-table renderer test are named in `pattern/` backgrounds.

### Turn 2 — design picks (all auto-picks, see the ledger)

The questions and picks are in the question ledger; the record holds the outcome.

### Turn 3 — lens review

Every lens fork returned a report.

- interactions 1 (`//lym:only` marker lost in the wiring fold): fixed; D6 keeps `TestCLIForm_EveryCommand` apart with its marker, and a marked test folds only into one with the same markers.
- interactions 2 (which name a scanner fold keeps): fixed by dropping the scanner folds (see bound-breaker 2).
- interactions 3 (`internal/driftengine` count could rise): fixed; producer flows are the existing producer tests, D2's tables join an existing test where one tests the rule, and D1 asks fewer lines, not fewer tests, of each package.
- interactions 4 and walkthrough 1 (one farmserve serve flow against cited names): fixed; cited tests stay beside the flow, trimmed to their cited rule.
- interactions 5 and walkthrough 5 (`TestRun` cited for `internal/runpusher`): fixed; D5 matches a citation only in the same package.
- walkthrough 2 and bound-breaker 1 (the 103 figure was wrong): fixed; D1's rationale rests on the guards being PATTERN tests, and the support log states the corrected figure.
- walkthrough 3 (own-user and RAM root tested twice): fixed; D4 trims each kept substrate test to one case through the real mode. Round 1 review F2 narrowed this: a cited test keeps one case per cited clause.
- walkthrough 4 and bound-breaker 3 (`internal/orchengine` has no `tier1` row): fixed; D7 states it as having no `tier1` cost.
- bound-breaker 2 and existing-paths 1 (scanner folds pair a support file with its only test): fixed; D6 keeps the support files and their single self-tests as they are.
- bound-breaker 4 (`test-growth-guard`'s count may include table rows): fixed; the open risk now states the dependency on its undefined count. Round 1 review F7 replaced that risk with a Constraints bullet stating the count the peer's code defines.
- bound-breaker 5 (`lymnet/farmserve/a_test.go` is a made-up path): fixed; D8 drops `cmd/lym/networkmodule_test.go`.
- bound-breaker 6 (drift lock and slot rows): fixed; D4 says a row asserts drift's own wait or refusal only.
- existing-paths 2 (wiring fold target): fixed with interactions 1; the fold builds an unmarked table.
- existing-paths 3 (`test-cut-dobby-batten`'s reliance on `internal/beamcli/dobbydeps.go`): fixed; added to Open risks, and D2's bound forbids assigning a deps field.
- existing-paths table note on `driftengine.UpdateScope`: rejected; it is a production export that other packages use, not an export-for-test, so D5 does not reach it.
- board-scope 1 (`lymnet/farmserve` git calls not measured, class `decision`): put to the parent under Open risks.
- board-scope 2 (guard allowlists keyed on moved test files): fixed; D8 gains the rule.
- board-scope 3 (`test-cut-loom-plan` missing from the conflict risk): fixed; `test-cut-shed` only reads the tree-sitter list D6 keeps, so it is not added.
- leanness 1: fixed with D1's new rationale.
- leanness 2: fixed; D5's list of citing backgrounds is cut to the rule.
- leanness 3 and 4: fixed; D8 states the ratchet rule without the file list, and Scope points at D8.
- leanness 5: fixed; the `tier2` column is dropped.
- leanness 6: fixed with bound-breaker 4.
- leanness 7: rejected; nothing to cut.
- leanness 8: fixed; the plan note keeps only the card order.

## Rejected alternatives

- **Rule moves in `cmd/lym`.** Its rules are the guards themselves, each one function over the tree, and its production code is the root wiring; a move would add production code for no rule a test reaches through a hub.
- **Deleting guards that look like re-checks of one package**, such as the board or raw git mutation guards. Each enforces a PATTERN entry over the whole tree, which no lower package's test can do.
- **Moving `lymnet/farmserve`'s decisions into `lymnet/farmcore`.** farmcore holds the hub side's decisions; the farm side's rules stay in their own package beside the code that acts on them.
- **A builder-call cap test per package, as the fabric engine has.** The cost baselines and `test-growth-guard`'s count baseline hold the regrowth line; a cap per package would duplicate them.
- **Raising a cost baseline for a new broad flow.** The cut aims down; a flow that would raise a count folds more tests instead.

## Review rounds

_No rounds yet._

## Question ledger

- Q1 (auto-pick): does `cmd/lym` take a rule move? Picked: no, fold only (D1, D6). Its tests are PATTERN guards named in the docs; the fold of scanner self-tests and wiring tests is the cut left.
- Q2 (auto-pick): which families move into pure functions? Picked: those D2 lists, the ones the exploration found proven through a hub, a spawned process or a loop; pure rules only fold.
- Q3 (auto-pick): where do `lymnet/farmserve`'s moved rules live? Picked: in `lymnet/farmserve` itself, not `lymnet/farmcore`.
- Q4 (auto-pick): how are the `tier1` costs of `lymnet/farmserve` and `internal/orchengine` stated, when no lym verb reports one? Picked: as having no `tier1` cost, with lines and counts given (D7); the farmserve point also goes to the parent under Open risks.
- Q5 (auto-pick): do the `tier3` smoke and contract tests change? Picked: no; no gate runs them and they need a live substrate (D5).
- Q6 (settled by the writer): file a test-cut note for `internal/driftcli`? Picked: yes; the run files it as a board note (Notes for the plan writer), a step within the run's limits.
