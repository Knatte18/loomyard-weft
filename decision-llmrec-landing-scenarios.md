## Goal

The fixer-fixed, fixer-spent and fix-review-rejected scenarios, recorded and replayed in landingshed

Takes: llmrec-kit-seams' kit, world and scenario-definition API, and its recorded conflict-resolved scenario as the model of a scenario
Delivers: D6's three landingshed scenarios: their fixture data and config defined once in the kit (row loomshed.NameFinalize, fixer-fixed's gate file a path FixCap.Exceeded lets through and an edit within landing.finalize_fix_max_lines, fix-review-rejected's fixer change deleting a test's assertion, model choice and turn limit); tier3 recording tests driving the real fixer table and fix review table, chair alone, over the real seatengine.Engine; the three recordings under the kit's testdata; and D5's landingshed step, the tier1 replays to each recorded outcome. Of the two-module criteria, this part observes the landingshed half.
Exports: the three scenario definitions in llmrec, with fix-review-rejected's fixer change and fixer-fixed's gate file and broken content

## Scope

The part changes these packages:

- internal/testkit/llmrec (about 250 changed lines)
- internal/landingshed (about 500 changed lines)

## Decisions

### D6 — Four scenarios, each recorded by a `tier3` contract test in the module that issues its session

- `conflict-resolved`: the merge resolver's conflict session removes the markers from a conflicted file
  and writes its report, ending done; it neither stages nor commits.
  Recorded by a `tier3` test in `internal/mergeresolve` driving the real `mergeresolve.Resolver.Resolve`
  over a real `fabricengine.Fabric` on a `hubforge` hub, as `internal/landingshed`'s tests build one;
  no new merge-surface fake is written, since `PATTERN-test-stand-ins` bars a stand-in for fabric.
- `fixer-fixed`: a fixer chair turn edits the file a failing gate reads so the gate passes,
  commits that edit as one single-parent commit, and then writes its report, ending done.
  A turn that left the tree dirty would meet the fixer's dirty-tree re-prompt in `internal/landingshed/fixerrun.go`.
- `fixer-spent`: a fixer chair turn whose gate fails on nothing the worktree holds writes its report
  and ends done without a fix.
- `fix-review-rejected`: a fix review chair turn over a fixer change that deletes a test's assertion
  writes a rejecting report with findings and ends done.
  The fixer scenarios and the fix review are recorded by `tier3` tests in `internal/landingshed`,
  driving the real fixer table and the real fix review table, each of the chair alone, over the real `seatengine.Engine`.
  A table with advisors interleaves tmux calls and is outside these scenarios.

Each scenario's fixture data and config is defined once in the kit,
so the recording test and every replaying test build the same fixture.
That holds the conflicted file's name and both sides, the gate's file and broken content,
the fix review's fixer change, the row, the model choice, and the turn limit the recording ran under.
Each `internal/landingshed` scenario runs under the `Finalize` row (`loomshed.NameFinalize`),
the row the queue rows run,
since the fixer and fix review report paths carry the row's name.
`fixer-fixed`'s gate file is a path `FixCap.Exceeded` lets through:
no test file by `planparser.IsAnyLanguageTestFile`, no `testdata` path and no gate or build-configuration file.
Its edit adds no test skip or build constraint and stays within the culprit row's `landing.finalize_fix_max_lines`,
so the culprit row lands without a fix review.
Each `tier3` test runs a real Claude session over real tmux, through `llmkit`,
and compares what lym read with the recording: outcome, turn-end readings, startup classifications and event kinds,
never free text.
Run with the kit's write flag, it writes the recording again into the kit's `testdata`, and saves only one that replays.

Rationale: the module that issues a session is where the real spec is built,
so recording there keeps the recorded launch exactly what production sends.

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

- A live model may not act as a scenario needs, such as fixing what `fixer-spent` must leave unfixed;
  the fixture must make the outcome the only one open, and a recording is retried only when it fails.

## Acceptance criteria

- D1, D2, D4: `tier1` tests in `internal/mergeresolve` and `internal/landingshed` replay each scenario
  through the real runner, the Claude engine from `internal/shuttleengines` and a reed over the replay,
  to the recorded outcome and readings, with no unanswered call,
  under bindings that differ from the recording's in every placeholder.
- D6: `tier3` contract tests in `internal/mergeresolve` and `internal/landingshed` record each scenario from a live
  Claude session over real tmux, compare outcome, turn-end readings, startup classifications and event kinds,
  and rewrite the recording under the kit's write flag.
- D6: every recording is committed under the kit's `testdata`, each with its source naming command, date,
  Claude version, tmux version, OS, engine and model choice.
