## Goal

The inventory docs and three PATTERN backgrounds name llmrec; a board note lists the session fakes left

Takes: llmrec-kit-seams' kit, its testkit os/exec exemption and its internal/shuttleengines caller-seam entry point, which the docs and backgrounds name
Delivers: D8 whole: docs/research/no-fake-other-modules.md and its shuttle-reed.md name llmrec; PATTERN-test-stand-ins' overview line and background, its 'Something outside the repository' bullets admitting a boundary two modules reach; PATTERN-test-isolation's Testkit section with D5's exemption; PATTERN-shuttle-provider-seam's caller-seam sentence naming llmrec and the worktree. D9 whole: one board note listing landingshed's fixer seat fake, mergeresolve's shedfake tests, the other shedfake shuttle users and tmuxrec's shuttlefake session world, each to move onto llmrec.
Exports: none

## Scope

The part changes these packages:

- docs/research (about 40 changed lines)
- pattern (about 40 changed lines)
- PATTERN.md (about 2 changed lines)

## Decisions

### D8 — The docs and PATTERN backgrounds name `llmrec`

- `docs/research/no-fake-other-modules.md` and `docs/research/no-fake-other-modules/shuttle-reed.md`
  stop saying the LLM-session stand-in does not exist, and name `llmrec`.
- `PATTERN-test-stand-ins`' background: its LLM-session section names `llmrec` as the one stand-in,
  below both the provider engine and reed, its screens in `tmuxrec`'s call format;
  its overview line changes as `## PATTERN changes` gives.
  Its section "Something outside the repository" changes with the overview line:
  the first bullet's "below the one module that reaches it in production" becomes "below the modules that reach it",
  and the second bullet's "kept in the one package that reaches the thing" admits a boundary that two modules reach,
  such as reed and the provider engine for an LLM session.
- `PATTERN-test-isolation`'s background: its Testkit section adds D5's `os/exec` exemption,
  in the shape of the `tmuxkit` and `lymbin` exemptions; the overview line stays as it is.
- `PATTERN-shuttle-provider-seam`'s background: its sentence on the caller-seam entry point names `llmrec`
  as its one caller with D3's seams, and the worktree that entry point takes; the overview line stays as it is.

Rationale: the inventory and the PATTERN backgrounds are where a later sweep looks for the stand-in.

### D9 — One board note names the session fakes left

A card files one board note, as the inventory's sweep step that removes the kits faking modules,
listing the session fakes this task leaves:
`landingshed`'s fixer seat fake, `mergeresolve`'s own `shedfake` tests, the other `shedfake` shuttle users,
and the `shuttlefake` engine in `tmuxrec`'s session world, each to move onto `llmrec`.

Rationale: the entry scopes the move to the landing queue's rows; the rest is sweep work only the operator promotes.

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

## Acceptance criteria

- Review: D8 — `docs/research/no-fake-other-modules.md` and its `shuttle-reed.md` name `llmrec` as the LLM-session
  stand-in, and the three PATTERN backgrounds carry D8's changes.
- Review: D9 — one board note lists the session fakes left, each to move onto `llmrec`.

## PATTERN changes

- `PATTERN-test-stand-ins` — changes: A test's stand-in: never for a repository module's state, records, config or output; drive the real module or move the test there. For something outside: below the modules reaching it, one per boundary, answering only recordings, held to it by a contract test.
- `PATTERN-test-isolation` — changes: Testing package: hermetic git and `tmuxkit.Main`; shared support in one `internal/testkit/<kit>/`; a read-only or unreadable directory via `permkit.Chmod`; hub fixtures via `hubforge`.
- `PATTERN-shuttle-provider-seam` — changes: Touching a provider or shuttle run: specifics only under `internal/shuttleengine/<engine>`, model-specs via `NewModelChoice`, a spec's prompt rendered for its launch's engine, a strand stopped via the stop verb, a negative finish after `allOutputFilesExist`.
