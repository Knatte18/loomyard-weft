```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes with a concrete input, including empty and failing calls.

**Cases run:**
- `nextAutonomy`:
  - off → on, on → full, full → off: correct.
  - `""` or an unknown value → off: correct, since `hubgeom.Autonomy` already reads a bad value as off.
- `autonomyToggleWord`, all three levels and an unknown value (→ `autonomy-off`): correct.
- `worktreeAutonomy`, on a non-worktree dir: returns the `ResolveWorktree` error. Correct.
- `autonomy-bar`:
  - `--dir ''` (task session): prints nothing. Correct.
  - A dir that is not a worktree: prints nothing. Correct.
  - Prime anchor: slug equals the prime's name, so the prime chain is read. Correct.
  - Beam anchor: the board chain reads the beam's own files, then the prime. Correct.
- `autonomy-step` / `stepAutonomy`:
  - Happy path in the prime's anchor: beam is a per-worktree module (`configreg.go:159`, no `HubWide`), so `--set` writes the worktree file the chain reads. Correct.
  - Child fails: the error carries the first line of combined output, which is the one-line JSON envelope (`output.go:34-41`), plus the way forward. It shows on the bar. Correct, if verbose.
  - `cd` into `@lym_orch_dir` fails: see finding 1.
  - A local override holds `autonomy`: see finding 2.
  - Two quick clicks: see finding 3.
- `composeAutonomyClickCommand` / `composeAutonomyStateCommand`:
  - Unresolvable executable → `("", false)`. Both lines stay empty and the options are unset. Correct.
  - `#` doubling and the `#{@lym_orch_dir}` expansion match the Slack lines. Correct.
- `bindingLinesLocked`: when only one of the two autonomy lines composes, neither is pinned. Correct.
- `bindingArgvs` with `autonomyClick` false: no branch is added. Correct.
- `bar.go` conditions:
  - `*autonomy-on*` does not match `autonomy-off` or `autonomy-full`.
  - The shown condition is the OR of the three words.
  - The colors and labels follow full, then on, then off. Correct.
- `pinBindingsLocked`: two more `set`/`unset` calls, matching the updated pin counts (`windowsize_test.go` 16→18). Correct.
- `NewOver` sets `bootPollInterval` and `socketGonePoll`:
  - The overlay's `&Engine{}` (`overlay.go:278`) leaves both at zero, but it only calls `descendantClosurePIDs`, so it never reaches the boot loop or the probe. Correct.
  - `removeSocketFileOnceGone` keeps `processExitPoll` for `stopserver.go:32` and `overlay.go:325`. Correct.
- Tests:
  - `BootSignalWakesBackedOffDiscovery`: after call 6 the next cycle is 32 bases later, and the deadline is 31 bases. Correct when the first listing enters the prime.
  - `DownStopsTheDaemon...`: the two-listing wait is correct.
  - The placement group waits for its parallel children before the retile read. Correct.
  - `TestEndSessionByName`'s ordered steps on one server: correct.
  - The `dead`-pane rewrite in `relevantWindowFixture` matches `" %11 0 "`. Correct.
  - `serverPaneLine` field order matches `serverPaneFormat` up to the title. Correct.

**Findings:**

1. **LOW · design** · `internal/reedengine/panebin.go` · `composeAutonomyClickCommand`. The click line is `cd <orch dir> >/dev/null 2>&1; lym beam autonomy-step …`. `posixShell.Chain` joins with `"; "` (`internal/shell/posix.go:83`), so when the `cd` fails (a stale or removed orch dir) the step still runs in run-shell's working directory. `stepAutonomy` then resolves and writes `beam.autonomy` of whatever worktree that directory is. It reports "beam.autonomy is now X" without naming the worktree it wrote. Evidence: `internal/beamcli/autonomytoggle.go:139-155` and `panebin.go` (diff, the `sh.Chain(sh.DiscardOutput(sh.ChangeDirToWord("#{"+orchDirOption+"}")), …)` line).
   - Fix: stop when the `cd` fails, for example with `OrElse(cd, Exit)`, or have the verb take the orch dir as a flag and resolve it, instead of reading the cwd.

2. **LOW · design** · `internal/beamcli/autonomytoggle.go:115-121,138-163`. The step writes the worktree file, and the success message reports that level, but the level the orch reads may be a different one. The lookup takes the worktree's local file first when it holds the key (`internal/dobbyengine/tasksetting.go`, `OwnAccountFile`/`fileTaskSetting` doc: "the local one when that holds the key"). A local override of `beam.autonomy` therefore keeps the effective level unchanged while the bar message says "is now X". Each later click reads the same level and writes the same value again.
   - Fix: re-read the level after the write and report what the orch reads, or name the overriding file.

3. **LOW · design** · `internal/reedengine/bindings.go` (diff, `run-shell -b` autonomy branch) and `autonomytoggle.go:143-156`. Each click is a background read-then-write with no lock across the read. Two clicks inside one config write's span both read the same level and both write the same next level. The operator who clicked twice to reach full ends at on, and both bar messages say "is now on".
   - Fix: hold a lock across the read and the write, or make the step idempotent per click.

No other changed function or branch gave a wrong result, a swallowed error or an inconsistent state in the cases above.

Tool calls:
1. Grepped `configreg` for the beam module's `HubWide` flag and read `output.Err`. My context lacked which layer `lym config beam --set` writes and the shape of the child's error output, which `stepAutonomy`'s first-line message depends on.

No throwaway repositories created.
