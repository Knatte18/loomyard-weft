```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I list everything that calls, reads or asserts it, and whether the diff leaves that correct.

**Per change: what it affects, and whether it is covered**

1. **`stepAutonomy` signature changed to `(dir, lymBinary, env)`** (`internal/beamcli/autonomytoggle.go:138`).
   - Production caller `autonomytoggle.go:107-110`: covered. It resolves `lymcwd.Getwd()` and passes `nil` env, so the child inherits this process's environment as before. A `Getwd` failure still reaches the same log and status-bar path.
   - Test caller `autonomytoggle_integration_test.go:46,64`: covered.
   - Doc comment `autonomytoggle.go:130-137`: covered. It now names `dir` and states the `env` contract.
   - No other caller, stencil, spec or doc names `stepAutonomy`. My search outside the package found none.
   - In-process readers of `FABRIC_SKIP_PUSH` (`fabricengine/spawn.go:28`, `fabric.go:101`) and `BOARD_SKIP_GIT` (`boardengine/skipenv.go:14`): covered. In the test process, the spawn returns `ErrSpawnUnderTest` without the variable. The child `lym config` gets both through `env`, and the override child at line 96 does too.
2. **`TestMain` unsets `agentname.StrandNameEnv`** (`testmain_test.go:17-20`).
   - The package's code readers (`hubstop.go:96`, `dobbydeps.go:312`, `cli.go:800`) now always see it unset under test: covered. No test in the package sets it; the grep found no remaining setter.
   - PATTERN-test-isolation (`TestMain` calls `HermeticGitEnv` and `tmuxkit.Main`): still holds.
   - PATTERN-test-speed (a support file names no tier): holds.
   - The three tests' "runs without t.Parallel" doc lines are removed and the unused `agentname` imports dropped: covered.
3. **Autonomy test made parallel, without `t.Chdir`/`t.Setenv`**: its "does not run in parallel" doc line is removed. Covered.
4. **Stale-config checks switched from `landingHub` to `hubforge.CopyHub`** (`dobbydeps_integration_test.go:846,862-863`).
   - `landingHub` is still used by other tests, so it is not left dead.
   - `boardkit.InstallReplay`, which `landingHub` used to call, is added explicitly in `TestWireDobby_StaleStampReconcilesTheHubBase`. It is not needed in the caps test, because `landingHub` already ran earlier in that test.
   - Covered.
5. **Re-exec poll sleep removed** (`dobbyreexec_unix_integration_test.go:129`).
   - `waitUntil` (`dobbyreexec_integration_test.go:21-30`) polls every 50 ms up to `reexecDeadline`.
   - The research reports that cite a "1 s poll" are measurement reports, which are exempt from staleness.
   - Covered.
6. **The study this change acts on**: the task acts on `docs/research/speed/test-time-remeasure-2026-12-06/report.md`, whose "Packages worth a fabricengine-style rewrite" section ranks `internal/beamcli`. Its preamble and its index entry are both left unchanged. Not covered; see finding 1.
7. **Commit messages**: neither commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer.
   - No assertion is widened. Dropping the one-second sleep does not loosen an assertion, and both stale-config tests keep their assertions.
   - No trailer is needed.

**Findings**

1. **BLOCKING, consistency.** Location: `docs/research/speed/test-time-remeasure-2026-12-06/report.md:3-10` and `docs/research/README.md:452-453`.
   - Summary: the change acts on the study but leaves its preamble at `status: open` / "open; nothing has yet acted on the study." It also leaves the index entry's outcome unchanged. PATTERN-research-preamble requires a change that acts on a study to update both in the same change.
   - Evidence:
     - `pattern/PATTERN-research-preamble.md`, Rule: "A change that acts on a study … updates the report's preamble and its index entry in the same change".
     - `report.md:7-9` and `README.md:453` show `open`.
     - The decision record's Goal cites this report's section as the reason for the task.
   - Fix: note the beamcli action in the outcome. The study ranks other packages too, so it may stay open with an outcome that names this action; `acted-on` is the other choice.

No throwaway repositories created.

Tool calls:
- Grep across the repo, outside `internal/beamcli`, for the changed symbol and test names and the changed test files: my context held only in-package grep results.
- Read of `pattern/PATTERN-research-preamble.md`, the acted-on report's preamble and its `docs/research/README.md` index entry: none of these were in the manifest.
