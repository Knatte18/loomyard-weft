## Goal

The landing queue's session-turn rows drive the real resolver and seats over llmrec worlds

Takes: the four recorded scenarios and their kit definitions from llmrec-kit-seams and llmrec-landing-scenarios, and the no-recording world
Delivers: D7 whole in internal/loomcli: the rows on resolvingShuttle, fixingSeats, spentFixerSeats, finalizingSeats, the default seats and the fix-review rows moved onto llmrec worlds in a file whose build constraint compiles it only on the recordings' OS; failingGate and culprit as package-level helpers; the bisect row kept on fail.txt; every moved row's model choice and turn limit from the kit; the no-recording world as the deps' default; no shedfake shuttle, fixer seat fake or exception comment left in finalize_queue_integration_test.go.
Exports: none

## Scope

The part changes these packages:

- internal/loomcli (about 900 changed lines)

## Decisions

### D7 — The landing queue's session rows run over `llmrec` worlds

In `internal/loomcli/finalize_queue_integration_test.go`:

- Rows on `resolvingShuttle` drive the real `mergeresolve.Resolver.Resolve` over a `conflict-resolved` world,
  the queue hub's conflict built from the scenario's fixture data.
  The parent-lock check during the session becomes a wrapper that passes each call to the real runner.
- Rows on `fixingSeats` drive the real `seatengine.Engine`, through `seatengine.RunnerShuttle`, over a `fixer-fixed` world.
- Rows on `spentFixerSeats` that run a fixer turn drive it over a `fixer-spent` world,
  and so do the rows that reach a fixer turn through the default seats,
  `AFailedBatchGateLeavesTheWorktreeOnItsUnmovedBranch` among them.
  They keep a passing wrapper over the real seats that counts runs and runs the row's hook at the turn,
  as `finalizingSeats` does, so the rows' fixer-run counts and the state they read at the fixer's turn keep their seam.
  With one fix attempt each, these rows pin the fixer's spent end, in place of today's no-report end;
  the no-report end stays pinned outside the queue file by the rows of `internal/landingshed/fixerrun_test.go`.
- `ACulpritLeaderWithNoAttemptLeftStopsWithNoFixer` has no fix attempt and runs no session:
  it keeps the counting wrapper over the world with no recording, and still pins the stop with no fixer run.
- Rows on `finalizingSeats` drive it over a `fixer-spent` world and keep their first-turn hook as a wrapper
  that passes each call to the real seats.
- Rows that record a fixer change for the leading run, `ARunWithAFixerChangeLeadsNoBatch` among them,
  reach the fix review session (`internal/landingshed/fixreview.go`, through `deps.FixerSeats.Run`).
  That review runs only over a fixer change past the caps, such as `landing.finalize_fix_max_lines`,
  and these rows build `fix-review-rejected`'s fixer change from the kit
  in place of their own `recordFixerChange` change;
  that change touches a test file, so it is past the caps.
  They drive it over a `fix-review-rejected` world with `deps.Config.FinalizeFixReviewRounds` at 1,
  so the rejection ends in the review-capped halt in place of a further fixer turn, and nothing lands.
- The culprit rows build their failing work and gate from the scenario they run over:
  the culprit fixer row over `fixer-fixed` takes that scenario's gate file and broken content in place of `fail.txt`
  and `test ! -e fail.txt`, and the culprit rows over `fixer-spent` take that scenario's gate.
  Every other row over `fixer-spent`, such as `AnotherLeaderLeavesARunWhoseOwnFixerWorks`,
  takes that scenario's gate in place of its own failing step.
  `failingGate` takes the gate's check;
  the bisect row `ABatchWhoseThirdRunFailsLandsTheFirstTwo` runs no session and keeps `fail.txt` and its check,
  so it still pins the gate runs over the whole chain and its prefixes, and which runs land.
  `failingGate` and `culprit` move from closures in the test function to package-level helpers of the queue test files,
  so the bisect row and the moved culprit rows share them.
- Every moved row takes its session's model choice and turn limit from the kit's scenario definition,
  in place of `deps.Config.Fixer` and `deps.Config.FixerTimeoutMin`.
- The default the test's deps take is the world with no recording, so a session a row did not expect fails it.
- A row's assertions on a report or on landed content follow what the recording's session wrote,
  not what the removed fakes wrote.
- The comments stating the exception go, and no `shedfake` shuttle or fixer seat fake remains in the file.

The rows keep their `tier1` tier.
The moved rows sit in a file of `internal/loomcli` whose build constraint compiles it only on the recordings' OS.
Bound of the move: on any other OS the moved rows do not run, and nothing in the queue tests covers their behaviours there.

Rationale: this is the entry's own goal; the PATTERN admits a passing wrapper, so the rows' timing hooks survive.

### Added after Discussion (parent, 2026-11-29): Order against fabric-core-merge-landing

Decision: Proceed now. Name fabric-core-merge-landing in Open risks as the peer that changes internal/mergeresolve, internal/loomcli/landingdeps.go and docs/research/no-fake-other-modules.md. It is expected to land first; this task then takes its changes at Parent-Align and builds D6, D7 and D8 on them.

Rationale: That run is past its code review and lands well before this run reaches its cards, so waiting would gain nothing; the second to land resolves the overlap.

### Added after Discussion (parent, 2026-11-29): Fallback when the tier3 recordings are not made

Decision: The run asks the operator to run the three tier3 recording tests when it reaches them. If the operator declines or a recording fails, the task lands the kit, the seams and the contract tests, and files D7's row move as a board note.

Rationale: The recordings are billed and only the operator may run them; a settled fallback keeps the run from stalling at its D7 cards.

### Added after Discussion (parent, 2026-11-29): Root comparison uses git's view of the worktree

Decision: D2's worktree-root comparison takes git's view of the worktree: tracked files and untracked files git does not ignore, which leaves out .lym/, the _lym junction and the git directory through fabric's .git/info/exclude. The scratch directory is a root only for the output files the session's spec names (shuttleengine.Spec.OutputFiles), not the whole directory. Drop the sentence that leaves out the run's own directory under .lym/. State the bound: an agent write under .lym/ outside the spec's output files is neither recorded nor refused. The plan checks that every hubforge pair worktree carries the .lym exclude.

Rationale: Settles Discussion round-2 finding F1 (carries F7): lym's own .lym writes (verify files, reed state, archived reports) would otherwise be recorded as agent writes or refused as deletions.

### Added after Discussion (parent, 2026-11-29): Hook snapshots and their order against file effects

Decision: In D2, the recorder snapshots at a captured hook invocation by watching the capture directory beside the tmux calls, snapshotting when a new capture file appears; each capture file carries a sequence number so hooks keep their order. In D4, the file effects first shown at a hook's snapshot fire before that hook replays. State the bound: a write the agent made after the hook but before its snapshot fires before the hook too.

Rationale: Settles Discussion round-2 finding F2 (carries F8): without an order, an after-edit hook replayed before its write hashes old content and the batching verb waits in real time.

### Added after Discussion (parent, 2026-11-29): Edit-record stamps join the stamp-time seam

Decision: Option (a): Claude.RecordEdit's stamp joins D3's stamp-time seam: the engine takes the stamp-time variable when it is set, else its clock. Add this to the Scope Out line's list of production changes and to the D3 tier0 criterion beside the scrub assertion. D3 and D4's one time base then covers the edit-loop watch.

Rationale: Settles Discussion round-2 finding F3 (carries F11), taking the review's recommended option, since (b) leaves the edit-loop watch untested over replay.

### Added after Discussion (parent, 2026-11-29): Landingshed scenario fixture fixes the row and the fix cap

Decision: In D6's fixture paragraph, each landingshed scenario runs under the Finalize row (loomshed.NameFinalize), so report file names match. fixer-fixed's gate file is a path FixCap.Exceeded lets through: no test file by planparser.IsAnyLanguageTestFile, no testdata path, no gate or build-configuration file, and its edit stays within landing.finalize_fix_max_lines, so the culprit row lands without a fix review. In D7, the fix-review rows build fix-review-rejected's fixer change from the kit.

Rationale: Settles Discussion round-2 finding F4 (carries F3), keeping D6's one-fixture rule.

### Added after Discussion (parent, 2026-11-29): Secret refusal matches each value raw and JSON-escaped

Decision: In the Constraints' secret sentence, the recorder matches each string value of the config directory's credentials file, and each account environment variable's value the engine reads, in its raw form and its JSON-escaped form, over every recorded byte: tmux answers, hook payloads, provider files and worktree writes.

Rationale: Settles Discussion round-2 finding F5 (carries F4): a whole-file raw match misses a token quoted inside a JSON transcript line or payload.

## Constraints

- `PATTERN-test-stand-ins`: what a replay answers is recorded from a real session, never written by hand;
  a test picks and orders recordings and writes no content into one.
  Each recording names its source; each kind has a `tier3` contract test.
- `PATTERN-shuttle-provider-seam`: only `internal/shuttleengines` imports or constructs a concrete engine,
  and its scan covers production files, which a kit's non-test files are.
- `PATTERN-test-isolation`: no non-test kit file spawns or imports a spawning kit, save D5's exemption;
  the kit's test files may.
- `PATTERN-test-speed`: only `tier3` tests reach an LLM, through `llmkit`; no gate runs `tier3`.
  No test skips by design: a test bound to one OS sits in a file only that OS compiles.
- Running `tier3` is the operator's call: the run asks its parent to run each recording test,
  and reads every recording before committing it.
  The recorder refuses to save a recording that holds a token value of the config directory's credentials file,
  each string value whose key names a token, such as the access and refresh tokens,
  or the value of an account environment variable the engine reads, naming where it sits.
  It matches each such value in its raw form and its JSON-escaped form,
  over every recorded byte: tmux answers, hook payloads, provider files and worktree writes;
  such a recording is recorded again, never edited.
  A secret that recurs on every take comes from the fixture or a missing binding, which is fixed before recording again.
- The Claude engine's hooks are shell one-liners and `lym` commands that `settings.json` declares;
  creel's hook commands call a bare `lym` and its idle waiter waits up to a day
  (exploration of `internal/shuttleengine/claudeengine`).
- `reedengine.Outside` is exported, so a package above reed can replay tmux.

## Auto-mode assumptions

- The kit is named `llmrec`, after `ghrec` and `tmuxrec`.
- Claude is the only engine recorded, since the landing queue tests run on the Claude engine.

## Open risks

- The rows cannot move until the recordings exist, and recording needs a billed live session the operator must approve.
  A declined or failed recording leaves D7 unmet.
- Checked: the queue hub can build each scenario's conflict and gate.
  Its conflict is a file committed on the parent and on the run (`commitOnParent` and the run's own commit),
  so it takes the scenario's file name and both sides,
  and its gate is the shell command `deps.VerifyCommand` returns, so it can read the scenario's gate file.

## Acceptance criteria

- D7: the rows named in D7 pass in `tier1` over `llmrec` worlds with the real `mergeresolve.Resolver.Resolve` and
  `seatengine.Engine`, the fix-review rows answered by the `fix-review-rejected` world.
- Review: D7 — `internal/loomcli/finalize_queue_integration_test.go` holds no `shedfake.MergeShuttle`,
  no fixer seat fake and no comment stating the stand-in exception.
