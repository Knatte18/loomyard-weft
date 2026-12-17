```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I attacked the record's claims, bounds and statements about existing code.

## Claims attacked

**Held**
- D1: only D and E edit `cmd/lym/filelength_test.go`. The guard forces each entry to equal its file's length, and no file of B, C or F is on the ratchet.
- D1/D10: the family tasks need not edit `builderbudget_test.go`. The cap fails only when the count goes over it (`internal/testkit/scankit/buildercalls.go:90`).
- D10: landings that lower baselines share no repository file. The record is `package-baselines.json` in the hub's gate directory (commit a5749f134's message).
- D2: a pusher under a copy ends before the test does. The cleanup kills any pusher whose cwd is under the test's temp root, and it runs before the fixture's removal.
- D2 in tier2: the cleanup registered at copy time runs after the later-registered tmux, driver and watchdog kills, so it doesn't cut them off.
- D2/D10: tier1 sleep stays 0 once the poll is a timer in a select (`costkit.go:13-14`). `gate-package-rat-followup-6a6f0c` will count such waits, but D10 pins its figures to today's counters.
- D3: no queue test calls either goto guard.
- D8: every read it lists as go-git goes through `readGoGit` (`refreads.go:36,52,106`, `blobread.go:458`, `merge.go:308`, `gitrepo.go:193,402`). The `runpusher` ref reads use the same methods.
- D8: go-git's `IsAncestor` walks the whole history on a false answer.
- D10 arithmetic: the family bars plus the untouched tests sum to about 11,670. Tier1's 10,000 plus the tier2 tests' 2,643 git calls and 2,681 processes fits tier2's 12,700 and 12,750.
- Constraints: the cause of the surviving pusher is now stated as unknown, and no decision rests on a guessed cause.

**Broken**
- D2 criterion: three repeated runs prove that no process is left (finding 1).
- D9 bound: only `lym loom drive` reaches the three constructors' seams (finding 2).
- D6 with D1: E changes only the files D6 names, and those files hold the approve and seed row tables (finding 3).
- D1: each task changes only the files named for it, tested on D and F (finding 4).
- D4 rationale: only the push over a real origin needs a hub (finding 5).
- D7: the skip verdict moves to the core with behaviour kept (finding 6).
- D1 table: A depends on nothing (finding 7).
- D2: five shapes cover every registration (finding 8).

## Findings

**1. MEDIUM, design, `decision-record.md#Acceptance criteria` (D2 bullet)**
- Summary: The criterion runs each family pattern "alone three times" and takes exit 0 as proof. `lym gate test` carries a passed run forward for an exact repeat on the same tree, so runs two and three can start no test.
- Counterexample: run one of `-run 'TestAwait_'` passes by luck of timing. Runs two and three have the same tree, tier and args, are answered from the green record, and exit 0. An intermittent leftover pusher is then accepted on one sample.
- The record knows of this: Constraints says "each run printed a fresh line, so none was carried". The D2 criterion, and the D3 to D7 figure criteria, ask for no such evidence. This is the rubric's "prescribed measurement with no proof it reaches the changed path".
- Evidence: `internal/gatecli/green.go:1-3` (records that carry a passed tier forward); `internal/gatecli/green_test.go:153` ("an entry under -count=1 covers an exact repeat of those args"); record Constraints, first bullet.
- Not checked: whether some flag forces a fresh start. I had no calls left to read `mustStartTests`.
- Fix: require each run to print a fresh `lym test cost:` line, and say the same for the D3 to D7 figures.

**2. MEDIUM, design, `decision-record.md#D9` (Bound)**
- Summary: The Bound says the seams of `landingDeps`, `driftDeps` and `parentLockDeps` are reached only by "`lym loom drive` with a live driver at tier2". `lym loom step` and `lym loom run` reach them too.
- Counterexample: `lym loom step` builds its shed with `buildLoomShed`, which calls `wireLanding` and so `landingDeps` and `parentLockDeps`. `lym loom run` calls `wireLanding` in `loomPreRun`. `driftDeps` is built inside `wire`, which `armAt` runs for every verb that isn't lightweight. The tier2 smoke flows already run `lym loom step`.
- The exemption's reason is therefore false as written. Whether `step` can run one of these rows at tier1 without tmux is not answered by the record.
- Evidence: `internal/loomcli/arm.go:289,549-558,599-605`; `internal/loomcli/sharedbootstrap.go:464-488,528`; `internal/loomcli/wiring.go:1314`; `internal/loomcli/smoke_drivingsurface_test.go:175,229`. Support-log's last rejected alternative repeats the claim.
- Fix: name `step` and `run` beside `drive`, and give the reason that holds: `run` brings reed up first (`arm.go:599`), and say what stops `step` at tier1.

**3. MEDIUM, design, `decision-record.md#D6`**
- Summary: D6 moves "the approve and seed row tables" to `loomcore` "out of the files they sit in", but no file in E's list holds them, so E can't do it within D1's bound.
- The approve and seed code sits in `discussionrecord.go` (`approveDiscussion`, `seedDiscussedRecord`), `autorunapprove.go` (`autorunApproveVerb`) and `raddleverbs.go` (`raddleApproveVerb`). None is in D6's Files.
- D6's trailing clause covers only files that use a moved function, not the files a rule moves out of.
- The two functions in `discussionrecord.go` are board and disk reads with error branches. I found no row table there. The phrase appears to come from the 2026-12-10 study, which names no file.
- Evidence: `internal/loomcli/discussionrecord.go:38,59`; `internal/loomcli/autorunapprove.go:96`; `internal/loomcli/raddleverbs.go:173`; the study's "What the tests check" table, records row.
- Fix: name the rule and its file and add that file to E's Files, or drop the phrase.

**4. MEDIUM, consistency, `decision-record.md#D1`**
- Summary: D1 says "Each task B to F changes only the files D3 to D7 name for it". For D and F that forbids editing the tier0 tests that call the functions they move. Only D6 has the clause that admits users of a moved function.
- Counterexample for F: moving `prepush.go`'s skip verdict breaks `prepush_test.go`, which calls `skipsCheck`. Moving `parkwait.go`'s choice breaks `parkwait_test.go`.
- Counterexample for D: moving `pawlwiring.go` or `landingdeps.go` rules breaks `pawlwiring_test.go` (`pawlRecheckLines`) and `landingdeps_test.go` (`rowEntry`, `fixerTestFileMatcher`).
- Evidence: the cross-file symbol map in context; D5, D6 and D7 Files lines.
- Fix: move D6's "files that use a moved function or constant, for that use alone" clause into D1, for every task. I found no file this would make two parallel tasks share.

**5. MEDIUM, design, `decision-record.md#D4`**
- Summary: The Rationale says "only the push over a real origin needs a hub", and D4 drops the owned-elsewhere cases. Those cases check a wiring that isn't in `internal/runpusher`.
- Counterexample: `pusherDeps` sets `deps.Parent.HandOver` to `pairteardown.HandOverOwnedElsewhere` in loomcli, for the landing target and for a beam parent. `TestParentPush_LandedRunsOwnedElsewhereAreHandedOver` asserts over a real hub that the pair is removed and that no origin branch holds the held records commit.
- A `runpusher` tier0 row can assert that hand-over is chosen, never that this seam tears down the right pair. The break it would miss removes a worktree, which is critical under the test-economy rule.
- Evidence: `internal/loomcli/pusher.go:223-226,245-247`; `internal/loomcli/parentpush_integration_test.go:577` and its `requireHandedOver` helper.
- Fix: keep one hand-over step in the first kept flow.

**6. LOW, design, `decision-record.md#D7`**
- Summary: D7 moves `prepush.go`'s skip verdict to `loomcore`. `skipsCheck` has the same shape D3 gives as the reason the goto guards stay: lazy injected reads and tier0 tests already.
- Counterexample for "keeps every verb's behaviour": if the facts are read up front, an unreadable status file on a prime worktree, or with pushes off, makes `skipsCheck` return an error, and `guard` then logs "pushing unchecked". Today those reads never run.
- Evidence: `internal/loomcli/prepush.go`, `skipsCheck` ("Each read runs only when the ones before it left the answer open") and `guard`'s first branch; `prepush_test.go` calls `skipsCheck`.
- Fix: keep `skipsCheck` in loomcli as D3 does for the guards, or say that its facts are read in phases.

**7. MEDIUM, consistency, `decision-record.md#D1`**
- Summary: The table still gives A's `depends_on` as "none", and Open risks still puts both questions to the parent. The added entries settle both.
- The arbiter entry for F11 orders the table edit, the Rationale sentence and the removal of the risk bullet. The parent entry says D1's `depends_on` column names `run-machinery-core` and `autonomy-two-levels` for D, E and F, and it doesn't.
- The parent files the tasks from this table, so filing it as it stands lets A start beside `autonomy-two-levels`.
- Evidence: record D1 table; the added entries on F10 and F11 and the two parent entries; Open risks.
- Fix: make the ordered edits. An edge on A satisfies both entries, and the table can also name the two tasks for D, E and F.

**8. LOW, consistency, `decision-record.md#D2`**
- Summary: D2 says every family-named registration folds into five shapes. At least one hub shape fits none of them.
- Counterexample: `wiringBackendPairShape` has `Anchor: "backend"`, and its test needs an anchor below the worktree root. Adding a pair or record to a "." anchored copy can't give that.
- Evidence: `internal/loomcli/wiringfamily_backendhub_test.go:31,45`.
- Fix: add the backend-anchored pair hub to D2's list.

## Tool calls
1. `scankit/buildercalls.go`, commit a5749f134 and the baseline lines of PATTERN-test-speed: context lacked whether the cap is an upper bound and where baselines are stored.
2. Grep of `internal/gatecli` for cached and carried runs: context lacked whether a repeated gate call starts its tests.
3. Callers of `wireLanding` and `wire`, and tests that run `loom step`: context lacked which verbs reach the landing deps.
4. Approve and seed functions, other hub constructors, the backend shape and `runpusher`'s reads: context lacked where the approve and seed rules sit.
5. `discussionrecord.go`, `arm.go` spans and `brokerrun.go`: context lacked their bodies.
6. `gate.yaml` commands, `tierrun.go`, `green.go`, `parentseams.go` and the `gitrepo` read methods: context lacked the tier1 command, the green record and the client each read uses.

I created no throwaway repository.
