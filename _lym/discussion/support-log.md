# Support log — test-cut-board-creel-slack

## Interview

### Turn 1 — exploration (no operator: autonomous run)

Read the entry, the board, the `test-cut` project, `lym loom peers`, the model commits `836cd4121`, `762fdbfba`, `42172d7c2`, `1031baff2` and `de651725f`, PATTERN-test-speed, PATTERN-test-stand-ins, PATTERN-test-isolation and PATTERN-loom-core.
No `Decision for test-cut-board-creel-slack:` note exists; no peer of the project has a record yet.
Five explore subagents, one per package, reported:

- `internal/boardengine`: 180 tests, 166 tier0; its 4090 tier1 git calls come from nine tier1 files (sync, owner, hold and registry writers, pushed status, push and Bolt replay, ended set, origin reconcile).
  No shared rig: about twenty per-file board builders.
  `boardtest`'s `TestSync` repeats the engine's sync test; its concurrency tests are tier0.
  `board_test.go` repeats the store tests through the facade.
- `internal/boardcli`: `TestCLI` is one ordered flow of about forty steps, many repeating engine refusals; intake is eleven narrow tests; the help schema test is listed removable in `docs/benchmarks/test-redundancy.md`.
- `internal/creelengine`: tier0 only, no git; few top-level tests with large case tables (`TestStore_Mail` about a hundred cases, many pinning wording); daemon tests over a real socket are already flows; tenting, delivery and verb validation are tangled with the store lock.
- `internal/creelcli`: `TestCreelCLI` builds a hub per subtest, which is most of its 923 git calls; many subtests repeat engine behaviour; two rigs.
- `internal/slackengine`: tier0 only, about 290 subtests over many per-loop harnesses; backoff, retry cap, mention-due, relay start and cursor pruning are decided inside loops; some tests re-check creel's rules.

Figures read on 2026-12-19, for scale; D8 has the change take its own.
Test lines (`wc -l` over `*_test.go`): `internal/boardengine` 20611, `boardtest` 749, `internal/boardcli` 5294, `internal/creelengine` 12149, `internal/creelcli` 6861, `internal/slackengine` 10051.
Tier1 git calls (`lym gate report` `package_costs`, tier 1 `latest`, Neve): `internal/boardengine` 4090, `boardtest` 224, `internal/boardcli` 324, `internal/creelcli` 923; `internal/creelengine` and `internal/slackengine` none.

### Turn 2 — design batch, settled by auto-pick

Each question with its recommended answer, picked under autonomous mode:

1. Scope: the touches list, plus `boardtest`; `internal/slackcli` and the shared kits out. Picked as recommended (D1 scope, assumptions).
2. Where moved rules live: unexported pure functions in their own package (recommended), or a new core package per area like `internal/fabriccore`. Picked in-package (D1).
3. Behaviour of a moved rule: unchanged words, read order and exported API (D2).
4. Rig: one rig file per package, hubs through `internal/hubforge` (D4).
5. Flows: per-package list (D5).
6. Deletions and their bound: a rule must sit in a row or flow first; critical cases keep a row (D6).
7. Regrowth guard: builder call cap on the three packages that build hubs (D7).
8. Proof for review: figures and a rule map in the change description (D8).
9. Standing fakes: not replaced here; the sweep is separate work; no new stand-in.
10. Redundancy report: not regenerated, since it is a measurement report.
11. PATTERN: no entry changes.

### Turn 3 — lens review

Six forks returned reports; each is saved beside this log.

- interactions 1 (cap counts sites, rig hides hub builds): fixed — D4's rig holds no hub builder, D7 states the site-count bound.
- interactions 2 (refusal words unguarded once wording pins go): fixed — D2 rows assert words and way forward; D6 deletes a wording pin only once such a row holds it.
- interactions 3 (creelengine "one case" against D6's kept cases): fixed in D5.
- interactions 4 (read order for facts-based rules): fixed — D2 takes PATTERN-loom-core's next-read clause.
- interactions 5 (slack bridge-in reaction): fixed — added to D3; D6 deletes only checks of creel's own values.
- interactions 6 (map granularity): fixed — D8's map names the absorbed top-level tests; D6 criterion per test.
- leanness D1 rationale argues a rejected alternative: fixed, trimmed.
- leanness figures and first open risk: fixed — figures moved here, risk dropped; D8 names the measurement.
- leanness D7 last sentence, fakes said thrice, slackcli said twice, D5 rationale repeats Goal: fixed.
- leanness second open risk generic: fixed, dropped.
- leanness "No PATTERN entry changes" line: fixed — the point now sits in D9's rationale, where background edits make it matter.
- leanness after-figure source: fixed in D8.
- board-scope D6 against the entry's "one past finding": fixed — D6 rationale says the repository rule wins.
- walkthrough 1, existing-paths 3, bound-breaker 2 (creelcli shared hub collides on pairs and journal): fixed — D5 has steps on their own pair slugs, each with its own daemon, socket and journal directory.
- walkthrough 2 (creelcli cap blind to `newRig`): fixed with interactions 1.
- walkthrough 3 and 4, bound-breaker 4 (internal and external test packages): fixed — flows and rig in the external test package, tables in internal test files.
- walkthrough 5 (D2 criterion without a referent): fixed — criterion rephrased to table literals.
- walkthrough 6, bound-breaker 1 (before figure has no source): fixed — D8 names a whole-package tier1 run per package before the first test edit and ties `latest` to it by its `measured` time; checked that `package_costs` is hub-wide and not per slug, and that a `lym gate test --tier 1 ./internal/creelengine` run prints a cost line its tier log records.
- existing-paths 1 (PATTERN backgrounds name holders): fixed — new D9.
- existing-paths 2 (broker smoke cut could drop tent bounds): fixed — D5 keeps every behaviour and step function the backgrounds name.
- existing-paths 4, bound-breaker 6 (cap does not reach `boardtest`): fixed — `boardtest` gets its own cap.
- bound-breaker 3 (eager reads): fixed with interactions 4.
- bound-breaker 5 (creelcli "fold only" contradicts the explore): fixed — D3 states that `internal/creelcli` has no rule move: `claimFor` has no branch, its host routes and broker dial always take the broker, and the tent-or-in-process choice lives outside scope, so its cut is a fold of `TestCreelCLI` and D6's deletions.
- bound-breaker 7 (skip bypass already pure): fixed — D3 folds it into `skipenv.go`'s test.
- bound-breaker 8 (`boardtest` test lines missing): fixed — figures above include it.

## Rejected alternatives

- A new core package per area (`boardcore`, `creelcore`, `slackcore`): adds leaf packages and PATTERN entries; the tier1 cost is in a few git edges, not in rules spread over a large I/O layer, and the entry allows rules to stay in the package.
- Replacing standing fakes (`creelfake`, `fakeSlack`, `fakeHub`, `fakeMailbox`) with real modules or recordings in this task: the inventory orders that sweep as separate work, and other packages' tests share the kits.
- Regenerating `docs/benchmarks/test-redundancy.md` for the touched packages: it is a measurement report of one run, and a coverage run of every test alone costs much for a doc that is not wrong about its run.
- Cutting `tier3` tests of `internal/creelcli`: no gate runs them, so the run could not prove what a cut keeps.
- A builder call cap on `internal/creelengine` and `internal/slackengine`: they build no hub, so the cap would guard nothing.
- Adding `internal/slackcli` to the scope: the touches list leaves it out, and D2 keeps the exported API it uses unchanged.

## Review rounds

### Round 1

Every finding fixed; the fixer-report has each one's disposition. These fixes replace earlier Turn 3 resolutions:

- F1 replaces walkthrough 1's resolution: on one hub the steps share its daemon, socket and journal, so D5 gives each step that breaks hub-level state a hub of its own.
- F2 widens interactions 6's resolution: D8's map and the D6 criterion name each deleted top-level test, subtest and table case.
- F3 replaces existing-paths 4's resolution: `boardtest` gets no cap, since its one hub test merges into the engine's sync flow.
- F6 replaces bound-breaker 7's resolution: the skip cases become rows of D5's writer flows, and `TestApplySkipEnv` stays.
- F7 narrows walkthrough 3 and 4's resolution: `internal/creelcli` keeps its flows and rig in its internal test files.

### Round 2

Every finding fixed; the fixer-report has each one's disposition.

- F1 replaces round 1's F1 resolution: a daemon also carries its start options, fake delivery, clocks and one journal id counter, so D5 states the rule for the shared hub and places each `TestCreelCLI` subtest itself; few steps share, and most keep a hub of their own.
- F2 corrects round 1's F6 resolution: the `BOARD_SKIP_PUSH` row pins `Board.writePushed`'s branch, not `commitBoardWriteAndPush`'s, and each host flow's top level is not parallel.
- F3 narrows round 1's F7 resolution: D4 names the `internal/creelcli` builders it replaces and the ones that stay.

## Question ledger

- Q1 scope — resolved, auto-pick: touches list plus `boardtest`; `internal/slackcli` out. Rationale: the entry's touches list is its scope.
- Q2 rule home — resolved, auto-pick: in-package pure functions. Rationale: entry allows it; no core package gain.
- Q3 behaviour kept — resolved, auto-pick: words, read order and exported API unchanged.
- Q4 rig — resolved, auto-pick: one rig file per package over `internal/hubforge`.
- Q5 flows — resolved, auto-pick: D5's list.
- Q6 deletions — resolved, auto-pick: rule first in a row or flow; critical cases keep a row.
- Q7 regrowth guard — resolved, auto-pick: builder call cap on `internal/boardengine`, `internal/boardcli`, `internal/creelcli`.
- Q8 proof — resolved, auto-pick: figures and rule map in the change description; after the lens review, the figures come from whole-package tier1 runs before the first test edit and on the tip, tied to `package_costs` by `measured` time.
- Q9 standing fakes — resolved, auto-pick: out of scope, no new stand-in.
- Q10 redundancy report — resolved, auto-pick: not regenerated.
- Q11 PATTERN — resolved, auto-pick: no change.
- Q12 PATTERN background holders — resolved, auto-pick after the lens review: a named holder keeps its name or its background line is repointed (D9).
- Tool note: `lym config get gate refuse_raw` refused two arguments; `lym config gate --print` read the gate config instead. Nothing broken.
