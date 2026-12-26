# Shorten the PATTERN background files and cap their size

The background files under `pattern/` had grown far past what a reader needs.
Each now keeps its rule and when it applies, the reason where the rule does not show it, its exceptions and bounds,
and the test that enforces it or the word that review alone does.
How a mechanism works inside, lists the code or a test's table already holds, and repeats of another text are gone.

| | Before | After |
|---|---|---|
| `pattern/` | 395,211 bytes | 231,656 bytes |
| `PATTERN.md` | 13,518 bytes | 13,692 bytes |
| Total | 408,729 bytes | 245,348 bytes |

## The cap

The format check in `internal/pattern` now fails a background file over 10 KB (10,240 bytes, `maxBackgroundBytes`).
Its message names the file, its size and what to cut or move.
The longest file, `PATTERN-test-speed.md`, is 9,868 bytes, down from 36,245, so no file needs an exception.

`TestCheck` gets one more row for the cap; there is no new test function.

## Design decisions

- No text moved to a `doc.go`: what was cut already stood in the code's own documentation, or was a list the code holds.
  `internal/pattern/doc.go` now says what a background file holds.
- Files that were already mostly rules, such as `PATTERN-test-stand-ins.md`, shrank little.
  `PATTERN-cwd-resolution.md` grew slightly, since it now names its enforcement.
- Entry names, file names and the headings other texts link to are unchanged.
- Five lines of `PATTERN.md` are reworded: `PATTERN-cwd-resolution` and `PATTERN-leaf-packages` for clarity,
  `PATTERN-config-layers` to name its rule on per-task beam settings,
  and `PATTERN-bolt-squash` and `PATTERN-pair-remote` to match the code, as below.
- A comment in `internal/lymcwd/enforcement_test.go` that quoted a list no longer in `PATTERN-fabric-boundary.md` is cut.

## Where text and code differed

The text now follows the code:

- `PATTERN-bolt-squash`: a Bolt realigns onto a chain that holds its last-held tip's twin.
  A folded day counts only while the Bolt is still at that tip (`RealignVerdict`).
- `PATTERN-pair-remote`, its line in `PATTERN.md`: there is one pusher per target, not one push per repository.
- `PATTERN-owner-machine`: a resume at Worktree-Create with no task worktree also runs no origin reconcile,
  and a continue pass is also refused when the task worktree is gone.
- `PATTERN-daemon-wakeups`: shuttle's `Wait`, its load-turn hold and `lym orch watch` keep a fixed interval while they spawn,
  `lymnet` has a file-event source of its own, and `unboundedWaitFiles` leaves out several waits the text listed.
  The text now names those files as a bound.
- `PATTERN-child-processes`: a test does hold the spawn log, `TestSpawnObservability_ProductionSpawnsAreLogged`.
- `PATTERN-lym-files`: a test does hold that only `lymdirs` spells `_lym` and `.lym`, for production path construction.
- `PATTERN-cwd-resolution`: more files than `lymcwd` may call `os.Getwd`; the text names `enforcementAllowlist`.
- `PATTERN-leaf-packages`: `internal/pattern` may not import `lymdirs`; the set is left to its test.
- `PATTERN-reed-panes`: the prompt Claude Code leaves after an API error also reads as an empty box,
  `loadHoldMaxAPIErrors` bounds the load retries, and `TestCLI_OrchRunnerReadsNoPause` pins part of the pause rule.
- `PATTERN-gate-slot`: `verifyRunAllowed` admits one more direct `verifyrun.Run` caller, so the text points at that table,
  and the wording on Finalize's pause hold follows `internal/verifytree/hold.go`.
- `PATTERN-cli-cobra`: the interactive verbs are `lym reed attach` and `lym reed watchdog`, built in `internal/reedcli`,
  and a command with subcommands and a visible flag is invocable only when it is runnable.
- `PATTERN-test-only-code`: the guard also leaves out methods of generic types, and it loads every `lymnet` package.
- `PATTERN-sole-parsers`: its list left out the merge fixer's and the fix review's reports.

It is not plain which side is right here, so the text is as it was:

- `PATTERN-config-layers` says only `configengine` reads a module's layer files.
  `internal/hubreconcile/reinterpret.go` and `internal/dobbyengine/autonomycells.go` read them directly.
- `PATTERN-fabric-boundary` lets `internal/configsync` name the sides in strings and comments,
  and more packages import `weftname` than `TestEnforcement_FabricVocabulary` admits.
- `PATTERN-child-processes` limits direct `os.Executable` calls, and `lymnet/farmserve` makes several more.
- `PATTERN-cli-cobra` lists the packages with no engine of their own without `claudecli`, `gatecli` and `helpcli`.
- `PATTERN-leaf-packages` says `buildinfo` imports nothing, and its test admits the standard library.
- `PATTERN-lym-files` says no ignore hides a stray lock file,
  and `internal/fabriccore/clonerules.go` says older hubs still hide some.
- `PATTERN-run-records` is marked as tested, and no test for its friction note rule was found.
- `PATTERN-test-only-code` admits only shared test helpers to its allowlist.
  The comment on `testOnlyCodeAllowed` also admits a function whose caller is not written yet.
- `PATTERN-reed-panes` names only the wait mark as display only; `internal/reedengine/doc.go` names more options.
- `PATTERN-test-isolation` says `tier3` tests import `llmkit`, whose package doc still says "`llm`-tagged".
- `PATTERN-test-stand-ins` states no exception for `internal/loomcli/finalize_queue_bisect_test.go`, which claims one.

Two other texts disagree with the code or a rule and are untouched:
the guard step in `internal/gatecli/stepsdoc.go` takes a guard's tier from a build tag,
and `docs/benchmarks/running-tests.md` allows a failing `git rev-parse` at `tier0`.

## Checks

The new text of every file was compared with the old one by a reader who had not written it,
and each rule, exception or bound found missing or changed was restored.
The tests were not run before this description was written; `go vet` and the comment and overview lints pass.

## Merge danger

**Door:** two-way
**Blast radius:** docs
