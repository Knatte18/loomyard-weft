```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on concrete inputs.

**Per function or branch: the case I ran, and the verdict**

- `accountConfigDir`:
  - Outside an area: `areaDir` nil, so `areaConfigDir` returns `"", false, nil`, and the result is `~/.claude-account2, false`. Correct.
  - Inside an area, number 1 whose `~/.claude-account1` links to `~/.claude`: the canonical forms match, so `areaNumber` is 0 and the result is `AREA/claude`. Correct.
  - `areaDir` fails with inside true (`LYM_AREA_DIR` unset): returns the home dir, false and the error. Every caller checks `err` first. Correct.
- `registeredAccounts`: one `areaConfigDir` failure fails the whole list. Every reader already handles that error. Correct.
- `accountLaunch` in an area, `markOnboardingDone` failing: returns the error and no env. Correct, but see finding 1.
- `markOnboardingDone`:
  - File absent: `ReadJSON` gives a nil map. `UpdateJSON` creates the dir, the mutate builds `{"hasCompletedOnboarding":true}`, and the file is written. Correct.
  - File `null`: decodes to a nil map, then the same path. Correct.
  - Key `false`, other keys present: merged, other keys kept. `RawMessage` is opaque to `keepUnknown`. Correct.
  - Key already `true`: no write. Correct.
  - Empty file, or malformed or truncated JSON: `ReadJSON` fails with `ErrDecode` and the launch is refused. See finding 1.
  - Directory created by `mkdirParents` with mode 0o755. See finding 3.
- `SetupWayForward`:
  - Record `{Account:"2"}`: names `lym claude login 2`. Correct.
  - No record, or a read error: names `<account>`. Correct.
- `loginStep`: inside true with an error still gives the area wording, as its comment says. Outside an area gives the plain verb. Correct.
- `checkLogin`, letter and number branches: messages now name the area directory and the step. Correct.
- `setupScreenShown`:
  - Recorded theme fixture: it has no `─` rule (its `╌` lines don't count), so `belowBox` is 0 and the needle matches. Correct.
  - Prose above `IdleInputBoxFixture`: the last rule sits above the footer, so the needle is excluded. Correct.
  - Capture ending in a rule line: `lines[len:]` is empty and gives false. Correct.
  - A setup heading inside a box drawn with `╭─╮` / `╰─╯` corners: the bottom border is the last rule, so the heading is excluded and the screen reads not-setup. That is a possible miss, but neither fixture is bordered, so I can't show it. Noted only.
- `Startup`: setup is checked before gates and ready, so the picker's `❯` no longer reads ready. Correct.
- `checkLivenessTick` `StartupSetup`:
  - Output files absent: returns `OutcomeDied`, so `awaitStartup` calls `abandonStartup(Died, nil)`. Correct.
  - Every output file present: returns `OutcomeDone`, so `awaitStartup` reports success with `started` false. That is the existing Done precedence. An empty `OutputFiles` gives false (`wait.go:1485`), so this never fires on an unawaited run. Correct.
- `notStartedError`:
  - cause nil, not started, setup shown: returns a `setupScreenError` holding the guide's step. `errors.Is(err, ErrNotStarted)` holds through `Unwrap`. Correct.
  - Any non-nil cause, or no setup shown: returns `ErrNotStarted`. Correct.
- `setupScreenError.Error`:
  - Empty `wayForward`: returns the bare text. Correct.
  - With a step: returns `"…; way forward: …"`. Correct.
- `startRetryable` with setup shown and the strand removed: returns false and the start fails after one launch. `startupSetupShown` belongs to each `Run`, so it never leaks to the next attempt. Correct.
- `shellOptionArgvs`:
  - `("", …)`: nil. Correct.
  - `"/usr/bin/bash"`, area: `default-command` is `"/usr/bin/bash --norc"`. Correct for bash.
  - `"/bin/sh"`, area: unchanged. Correct.
  - Outside an area: unchanged. Correct.
  - zsh and fish in an area: see finding 2.
- `pinGeometryOptionsLocked`: the flag goes in exactly when `BootArea` is non-nil. Correct.

**Findings**

1. **MEDIUM, design.** A malformed or empty `.claude.json` in an area config directory blocks every launch on that account, the operator's own `lym claude login` included, and the error names no way forward.
   - Location: `internal/shuttleengine/claudeengine/accountenv.go:320-323` (`markOnboardingDone`).
   - Evidence: `state.ReadJSON` wraps `ErrDecode` on unmarshal failure (`internal/state/state.go:139-143`). `markOnboardingDone` returns that error, and `accountLaunch` (`accountenv.go:289-292`) refuses.
   - `OperatorLaunch` calls `accountLaunch` (`accountregistry.go:314`), so the recovery step fails the same way. The readers that go through `accountLaunch` fail too: `rowConfigDir`, `launchConfigDir` and `areaKnownConfigDirs`.
   - No data is lost, but the first boot this task fixes ends at an error with no step for the operator.
   - Fix: on `ErrDecode`, skip the seed (log at Warn and let Claude Code handle its own file), or add a `way forward:` that names the file to repair or remove.

2. **LOW, design.** Under zsh or fish, the pane's shell still reads a home-folder startup file. tmux runs `default-command` through `default-shell -c <command>`, and `default-shell` is still the bare `shellPath`.
   - Location: `internal/reedengine/windowsize.go:64-71`.
   - What the outer process reads:
     - zsh: `zsh -c "…zsh --no-rcs"` sources `/etc/zshenv` and `~/.zshenv`.
     - fish: `fish -c "…fish --no-config"` reads `~/.config/fish/config.fish` and `conf.d`.
     - bash: `bash -c` reads nothing but `BASH_ENV`, so bash is correct.
   - So the "no startup file" claim, and the docs that repeat it, hold only for bash. In an area these reads are refused, and fish may print the refusal on every pane, as bash did before.
   - Evidence: the pins set `default-shell` to `shellPath` and `default-command` to `shellPath + " " + flag` (`windowsize.go:69-71`). I'm going on how tmux runs `default-command`, not on a tmux run.
   - Fix: in an area, pin `default-shell` to a shell that reads no rc when given `-c` (such as `/bin/sh`), or check zsh and fish in a tmux-tier test.

3. **LOW, design.** The seed creates an area account's config directory with mode 0o755. That directory later holds `.credentials.json`.
   - Location: `internal/shuttleengine/claudeengine/accountenv.go:327`.
   - Evidence: `UpdateJSON` calls `mkdirParents`, which uses `os.MkdirAll(dir, 0o755)` (`internal/state/state.go:66`). `RegisterAccount` creates account directories with 0o700 (`accountregistry.go:206`).
   - The credentials file is 0600 by Claude Code, so only listing is exposed.
   - Fix: create the directory with 0o700 before the update.

Tool calls:
1. Read `state.keepUnknown`, `shuttleengine.allOutputFilesExist` and `areaengine.EngineConfigDir`. The manifest lacked how map keys merge on rewrite, whether an empty `OutputFiles` reads as done, and what `areaDir` answers on error.

No throwaway repositories were created.
