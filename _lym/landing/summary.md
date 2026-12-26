# Shorten the PATTERN background files and cap their size

The background files under `pattern/` had grown far past what a reader needs.
Each now keeps its rule and when it applies, the reason where the rule does not show it, its exceptions and bounds,
and the test that enforces it or the word that review alone does.
How a mechanism works inside, lists the code or a test's table already holds, and repeats of another text are gone.

| | Before | After |
|---|---|---|
| `pattern/` | 395,211 bytes | 232,785 bytes |
| `PATTERN.md` | 13,518 bytes | 13,769 bytes |
| Total | 408,729 bytes | 246,554 bytes |

## The cap

The format check in `internal/pattern` now fails a background file over 10 KB (10,240 bytes, `maxBackgroundBytes`).
Its message names the file, its size and what to cut or move.
The longest file, `PATTERN-test-speed.md`, is 9,945 bytes, down from 36,245, so no file needs an exception.
The check also reports a background file it cannot read.

## Design decisions

- No text moved to a package's `doc.go`.
  `internal/pattern/doc.go` now says what a background file holds.
- Entry names and file names are unchanged.
- Some lines of `PATTERN.md` are reworded: `PATTERN-cwd-resolution` and `PATTERN-leaf-packages` for clarity,
  `PATTERN-config-layers` to name its rule on per-task beam settings,
  and `PATTERN-bolt-squash` and `PATTERN-pair-remote` to match the code, as below.
  Entries whose backgrounds name an enforcing test gain the `(test)` marker.
- A comment in `internal/lymcwd/enforcement_test.go` that quoted a list no longer in `PATTERN-fabric-boundary.md` is cut.

## Where text and code differed

The text now follows the code:

- `PATTERN-bolt-squash`: a Bolt realigns onto a chain that holds its last-held tip's twin.
  A folded day counts only while the Bolt is still at that tip (`RealignVerdict`).
- `PATTERN-pair-remote`, its line in `PATTERN.md`: there is one pusher per target, not one push per repository.
- `PATTERN-owner-machine`: a resume at Worktree-Create with no task worktree also runs no origin reconcile,
  and a continue pass is also refused when the task worktree is gone.
- `PATTERN-daemon-wakeups`: shuttle's load-turn hold keeps a fixed interval while it spawns,
  `lymnet` has a file-event source of its own, and `unboundedWaitFiles` does not hold every unbounded wait.
- `PATTERN-child-processes`: a test does hold the spawn log, `TestSpawnObservability_ProductionSpawnsAreLogged`.
- `PATTERN-lym-files`: a test does hold that only `lymdirs` spells `_lym` and `.lym`, for production path construction.
- `PATTERN-cwd-resolution`: more files than `lymcwd` may call `os.Getwd`; the text names `enforcementAllowlist`.
- `PATTERN-leaf-packages`: `internal/pattern` may not import `lymdirs`; the set is left to its test.
- `PATTERN-reed-panes`: the prompt Claude Code leaves after an API error also reads as an empty box,
  `loadHoldMaxAPIErrors` bounds the load retries, and `TestCLI_OrchRunnerReadsNoPause` pins part of the pause rule.
- `PATTERN-gate-slot`: `verifyRunAllowed` admits one more direct `verifyrun.Run` caller, so the text points at that table,
  and the wording on Finalize's pause hold follows `internal/verifytree/hold.go`.
- `PATTERN-cli-cobra`: the interactive verbs are `lym reed attach` and `lym reed watchdog`,
  and a command with subcommands and a visible flag is invocable only when it is runnable.
- `PATTERN-test-only-code`: the guard also leaves out methods of generic types, and it loads every `lymnet` package.
- `PATTERN-sole-parsers`: its list left out the merge fixer's and the fix review's reports.

It is not plain which side is right in these, so the text is as it was:

- `PATTERN-daemon-wakeups` asks a wake that spawns to double its wait,
  and shuttle's `Wait` and `lym orch watch` both poll at a fixed interval.
- `PATTERN-config-layers` says only `configengine` reads a module's layer files.
  `internal/hubreconcile/reinterpret.go` and `internal/dobbyengine/autonomycells.go` read them directly.
- `PATTERN-fabric-boundary` lets `internal/configsync` name the sides in strings and comments,
  and more packages import `weftname` than `TestEnforcement_FabricVocabulary` admits.
- `PATTERN-child-processes` limits direct `os.Executable` calls, and `lymnet/farmserve` makes several more.
- `PATTERN-cli-cobra` lists the packages with no engine of their own without `claudecli`, `gatecli` and `helpcli`.
- `PATTERN-leaf-packages` says `buildinfo` imports nothing, and its test admits the standard library.
- `PATTERN-lym-files` says no ignore hides a stray lock file,
  and `internal/fabriccore/clonerules.go` says older hubs still hide some.
- The comment on `testOnlyCodeAllowed` admits an allowlist entry for a function whose production caller is not written yet,
  and `PATTERN-test-only-code` does not.
- `PATTERN-reed-panes` names only the wait mark as display only; `internal/reedengine/doc.go` names more options.
- `PATTERN-test-isolation` says `tier3` tests import `llmkit`, whose package doc still says "`llm`-tagged".
- `PATTERN-test-stand-ins` states no exception for `internal/loomcli/finalize_queue_bisect_test.go`, which claims one.

Two other texts disagree with the code or a rule and are untouched:
the guard step in `internal/gatecli/stepsdoc.go` takes a guard's tier from a build tag,
and `docs/benchmarks/running-tests.md` allows a failing `git rev-parse` at `tier0`.

## To check by hand

- `pattern/PATTERN-daemon-wakeups.md`, the backoff rule: it now states exceptions it did not state before,
  for shuttle's load-turn hold, the peer service's discovery loop and the Windows host's status feed.
  The old text gave their intervals only in its list of waits; confirm that they are exceptions.
- `pattern/PATTERN-peer-join.md`, `Linking through a relay` and `Linking over SSH`:
  check that the rules on who a machine admits are all there.
- The whole test suite was not run on this change; the guard tests and the tests of `internal/pattern` pass.

## Merge danger

**Door:** two-way
**Blast radius:** docs
