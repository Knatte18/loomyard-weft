```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes with one concrete input.

**Cases run:**
- `checkoutRedFirstCall.run`, no fitting tier: exits with the unjudged code and the kind's no-fit reason. Correct.
- `run`, every fitting tier's `dir` holds none of the files (for example an absolute `dir`): each tier adds a reason, `ran` stays false, and the call exits unjudged with those reasons. Correct.
- `run`, export, keep or link fails: `removeLinks` is deferred before the error check and `RemoveAll` is deferred earlier. Defers run last-in first-out, so the links go before the directory and the removal never reaches the worktree. Correct.
- `run`, a signal during a tier: exits 128 plus the signal number. Correct. A signal during the worktree build comes before `catchTerminatingSignals` is set up; the tied child still dies with it. Acceptable.
- `run`, a tier run whose cases name no changed file, with tier exit 1 (failing tests under a wrong vitest root): the reason reads "exited 1 before any test ran: …", which is false because tests ran. Wrong (F3).
- `judgeCheckoutRun`, unreadable file: unjudged without `noTestRan`, `unjudgedCode` is `cmp.Or(code, 1)`, exit 1 (step 1). Correct. Zero cases: `noTestRan` with the kind's cause. Correct.
- `judgeTypeScriptRedFirst`, `dir` `web` and classname `src/failing.test.ts`: joined to `web/src/failing.test.ts`, red. Correct.
- Same, `dir` `.`: `path.Join` gives `src/x`. Correct.
- Same, a suite named for a load failure (`vitest-load-error.xml`): red through the failed case and the failed suite. Correct.
- Same, every case of the file skipped: matched, `ran` empty, green, then the aggregate "no tier's run ran …" makes it unjudged (step 3). Correct.
- Same, one file matched and another unmatched, no red: green, then the aggregate's unran check makes it unjudged. Correct.
- Same, nothing matched: unjudged with the vitest-root cause. Correct.
- `filesUnderTierDir`: `dir` `.`, `web` (prefix `web/`, so `webapp/x` is excluded) and an absolute `dir`, which yields nil. Correct.
- `runTypeScript` selection: a deleted test file is dropped by the `Stat`, a renamed one keeps its new path, and an empty selection gives the no-test exit. Correct. A `Stat` failure other than not-exist also drops the file silently. Negligible.
- `ensurePackages`, packages present: returns nothing. Correct. No build command: refusal with a way forward. Correct. Build exits 3: refusal "gate.build exited 3 in the worktree". Correct. Build passes but makes nothing: refusal naming the hub doc. Correct.
- `ensurePackages` and `buildInWorktree`, the build times out, the call is cancelled, or the shell cannot start: `exitCodeOf` gives 1, and the message says the build "exited 1" and to read its output. Misreported cause (F2).
- `buildInWorktree` environment: `os.Environ()` plus the build's env. That leaves out `gateEnv`'s hub env module entries, the stripped strand name and trace id, the stripped prebuilt variable and the build-server switches. Wrong (F1).
- `holdsPackages` and `packageDirs`, Python with `.venv` under the tier `dir` `app`: the root and `app` are both checked, so the build is skipped. Correct.
- `keepHeadTestSide`, TypeScript: `web/test/helpers.ts` keeps the head text and `web/src/halve.ts` keeps the base text. Correct.
- `runPython` and `judgePythonRedFirst`, refactored: selection, targets, the collection-error red rule and the exit-0 green rule are unchanged. Unran is now matched by label instead of by `Node()`; labels are node ids. Correct.
- `readJUnitResults`: `failedSuites` comes from the suites' `failures` and `errors` attributes, and `cases` now holds every case. Correct.
- `planTierRuns`: with a checkout root and a row whose `red_first_shared_build` is false, `SharedBuild` is cleared; the dotnet row keeps it. Only the red-first kinds set `checkoutRoot`. Correct.
- `TiersValue`, scoper `typescript` with tiers: the language line is spelled from the glyph alphabet. Correct. Scoper set but no tier declared: it returns `none` with no language line, so a TypeScript hub's plan leaves the key out and defaults to go (F4).

**Findings:**

F1. MEDIUM, design. `internal/gatecli/redfirstcheckout.go:285` (`buildInWorktree`): the worktree build runs with `os.Environ()` plus the build's env instead of the gate's child environment.
- The gate's own build runs under `gateEnv(os.Environ(), hubEnv)` (`internal/gatecli/run.go:232` and `:979-986`).
- `gateEnv` adds the hub env module's entries, such as a `PATH` that puts the hub's `node` or `uv` first. It strips the strand name, the trace id and the prebuilt `lym`, and sets the build-server switches.
- So the red-first build can fail, or use another toolchain, where the same `gate.build` passes in `lym gate test`. It also leaks the strand variable into the child.
- Fix: load the hub env as `runTest` does and build `cmd.Env` from `gateEnv(...)` plus `renderBuildEnv(step)`.

F2. LOW, design. `internal/gatecli/redfirstcheckout.go:255-257` (`ensurePackages`) and `:289` (`buildInWorktree`): three different failures all read as "the build exited 1; read the build's output above".
- A build that hits `timeout_min`, is cancelled, or whose shell cannot start gets `exitCodeOf(err)`, which is 1 for a killed or unstarted child.
- `runBuild` tells these apart: `BuildTimeoutLine` and the "could not start the shell" refusal (`internal/gatecli/build.go:62-66` and `:82-90`).
- So a timeout is reported as a build failure with nothing in the output to read.

F3. LOW, design. `internal/gatecli/redfirstcheckout.go:181-186` (`run`, the `noTestRan` branch): a tier that exits non-zero gets the reason "exited N before any test ran".
- `judgeTypeScriptRedFirst` sets `noTestRan` when tests did run but no classname matched a changed file (vitest-root mismatch with failing tests).
- So the message claims no test ran when vitest ran and failed tests. The appended root cause then contradicts the prefix.

F4. LOW, design. `internal/gateslot/tiers.go:751-753` (`TiersValue`): a hub with no tiers returns `none` before the language line is added.
- The overview block says to leave `language` out when the lists hold no language line (`contracts/stencils/loom/loom-block-plan-overview.md`, diff line 22).
- So a TypeScript or Python hub with no tiers declared gets plans that default to `go`.

Tool calls:
1. Read `TiersValue`'s full body, `gateTiersOrNone` and the `TiersValue` callers: the context held only the diff hunk, not the early return for an empty tier map.

No throwaway repositories were created.
