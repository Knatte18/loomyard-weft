```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change the diff makes, I found what reads or asserts it and checked whether the diff leaves any of it wrong.

**Per change, the affected set and whether it is covered**

1. **`checkStart` signature, from `(guarded []string, check checkFunc)` to `(guard tentGuard, seams tenterSeams)`.** Callers are `codeRunConfinement` (tenter.go:140), `reviveLine` (tenter.go:364) and `checkTenterStart` (tenter.go:462). All are updated. Covered.
2. **`Runner.guardedPaths` removed and replaced by `tentGuards`.**
   - No remaining Go caller.
   - `rundir.go:173`'s `GuardedPaths` field is the engine's own list and is unchanged.
   - `checkSessionStart`'s other callers in `tentingrestart.go:79` and `:165` now also run the socket check, which is intended under D7.
   - Their fixtures go through `newFixture`, which wraps its seams in `quietTentSockets`. Covered.
3. **Tests that build `tenterSeams` literals.**
   - Every test literal is wrapped in `quietTentSockets`, apart from `tenterreach_test.go:92`, which fills its own socket seams.
   - The two production `tenterSeams{}` at tenter.go:64 and :275 keep the real resolvers.
   - Covered.
4. **`capPaneMemoryLocked` now returns an int.** Its one caller is spawn.go:105. Covered.
5. **`runShellCheck` renamed to `runCheck`, and stdout added to the refusal text on a non-zero exit.**
   - Callers `Check`, `CheckLine` and `CheckSockets` are updated.
   - No test asserts the old refusal text.
   - The message helper `checkOf` (tenting.go:958) still says "the start's shell exited N" when the checker is now the `lym` probe verb. This is finding F3.
6. **`clearAllPaneBindings` becomes `clearAllPaneBindingsLocked` at the rebirth sites.**
   - lifecycle.go:689 and :797 and generation.go:153 are updated.
   - serverpanes.go:165 keeps the plain form on a copy in `bindingsHeldIn`. That is correct, since it is no rebirth.
   - Covered.
7. **New hidden reed verb `tent-socket-probe`.**
   - It is wired into reedcli's `AddCommand` and its pre-run skip.
   - `cmd/lym/clitree_test.go:221` requires the internal audience on a hidden verb, and the verb carries it.
   - reedcli's package doc (`internal/reedcli/doc.go`) lists the hidden verbs (`arm-window`, `place-window`) but not the new one. Only cli.go's file header names it. This is finding F2.
8. **Guarded paths and refusals widened to the identity, broker, tmux, reed and creel directories plus the socket check, with revival and code-run now refusing writable paths.**
   - The headers of tenter.go and the new tenterreach.go are updated.
   - shuttleengine's package doc (`internal/shuttleengine/doc.go:68-91`) still lists the old probed paths. It still says only "A path the session could write or redirect fails the launch", and does not mention the socket check or the revival and code-run refusals. This is finding F1.
9. **New `lymdirs` names.** `lymdirs/doc.go` names both directories. `pattern/PATTERN-lym-files.md:95-100` adds both bullets, and `:87-90` (shuttleengine guards the path; Down and pairteardown delete it) is honoured by the diff. Covered.
10. **The reedengine package doc's identity paragraph.** It is updated and matches the code. Covered.
11. **Commit messages and departures.**
    - The `Pattern-Departure: PATTERN-lym-files` trailer on abe22f33 names `<anchor hash>/<guid>` in place of `<socket key>/<guid>`.
    - PATTERN-lym-files.md:87-88 requires one directory per anchor for a worktree's state that a confined session must not reach, so the entry forbids the answer key's layout. The trailer holds.
    - The other commit messages match the diff. Covered.
12. **Declared PATTERN changes.** This round's directive declares none, so there is nothing to check.

**Findings**

- **F1 — LOW, consistency.**
  - Location: `internal/shuttleengine/doc.go:68-91`.
  - The package doc's description of the check start was not updated for this change. It lists the old guarded paths only, and omits the strand identity and broker run directories, the tmux socket directories, reed's and creel's socket directories, and the connect-and-bind socket check.
  - It also still says only a launch fails on a writable guarded path, while revival and code-run now refuse too. The restart paragraph at :90-91 likewise omits a socket refusal.
  - Evidence: doc.go:68-76 and :90-91, against tenterreach.go `tentGuards` and tenter.go:182-197.
- **F2 — LOW, consistency.**
  - Location: `internal/reedcli/doc.go:49-52`.
  - The package doc names the module's hidden verbs (`arm-window`, `place-window`) but not the new hidden `tent-socket-probe`, which runs inside a tent from any directory and skips the group pre-run.
  - Evidence: doc.go:50-52, reedcli/socketprobe.go:61-81, and cli.go:188.
- **F3 — NIT, consistency.**
  - Location: `internal/tenting/tenting.go:958` (`checkOf`).
  - Now that `runCheck` also runs the `lym` probe verb, a non-zero exit of that verb is reported as "the start's shell exited N".
  - Evidence: tenting.go:907 calls `checkOf` for every checker, and sockets.go:109 calls `runCheck` with `lym`.

Tool calls:
1. Grepped for callers of `checkStart`, `guardedPaths`, `runShellCheck`, `capPaneMemoryLocked` and `checkTenterStart`, and for docs naming them, since the manifest held only the diff's own call sites.
2. Grepped for other callers of `checkSessionStart`, `tentGuards` and `outsideTentGuards`, for guarded-path wording in the pattern and package docs, and for reedcli's verb lists, since these sit outside the diff.
3. Read shuttleengine/doc.go:60-100, reedcli/doc.go:20-60 and tentingrestart.go's two `checkSessionStart` sites, to check the docs and callers the previous grep found.
4. Grepped for `tenterSeams` literals not wrapped in `quietTentSockets`, and for CLI tests that assert a hidden verb's audience, to find test fixtures the new seams affect.

I created no throwaway repositories.
