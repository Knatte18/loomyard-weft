# Area hub first boot: seed Claude onboarding and name the login step

On a fresh area hub, `lym area start` succeeded and `lym beam start` then failed with "the provider never became ready".
The pane showed Claude Code's first-run theme picker, under `bash: ~/.bashrc: Permission denied`.
Three defects combined:

- Inside a closed area every Claude launch runs on the area's own config directory, but the login check stat'ed the account's directory in the home folder.
  The host's login passed the check, and the session opened in an empty area directory with no login and no completed onboarding.
- Claude's startup check reads the selection caret `❯` as its ready marker, and the theme picker draws one.
  The picker read as ready, the start waited out its window for a session-start line, failed with no hint of the cause, and was retried onto the same screen.
- The area grants no read on the home folder, so every interactive pane shell failed to read its rc file.

## What changes

**Pane shells start with no startup file in an area** (`internal/reedengine`).
A session of a hub that runs in a closed area pins `default-command` to the shell plus its no-startup-file flag:
`--norc` for bash, `--no-rcs` for zsh, `--no-config` for fish; any other shell starts as before.
Outside an area nothing changes.

**A setup screen ends the start at once** (`internal/shuttleengine`).
A new startup state, `StartupSetup`, stands for a provider's first-run setup or login screen.
The startup probe ends such a start at once as died, `startRetryable` refuses to relaunch it,
and the error leads with "the provider shows its first-run setup or login screen, which no run answers; way forward: …" in place of "the provider never became ready".
The error still matches `ErrNotStarted`, so every classifier of a not-ready start keeps working.
An engine names the way forward through the optional `SetupScreenGuide` interface.

**Claude recognises its first-run screens** (`internal/shuttleengine/claudeengine`).
`Startup` classifies the theme picker and the login method picker as `StartupSetup` from their headings.
A heading counts only below the last input-box rule, so transcript prose that quotes one still reads as ready.
`SetupWayForward` names `lym claude login <n>` for the account the run directory's `account.json` records.

**The login is judged where the session reads it** (`claudeengine`).
Inside an area an account's config directory is now its area directory for every reader of the registry:
the login check, the usage token read, the transcript reader and `lym claude account` listings.
A refusal's way forward names `lym claude login <account>` in a shell of the hub's area, which `lym reed attach` opens from a host shell in the worktree.
So a fresh area hub's `lym beam start` now refuses before it launches anything, naming the account and the step.

**Onboarding is seeded** (`claudeengine`).
A launch inside an area first sets `hasCompletedOnboarding: true` in the area directory's `.claude.json`.
It keeps every other key, and leaves a file that already sets it untouched.
`lym claude login`, run inside the area, goes through the same launch, so the operator's login session also skips the theme picker.

**Docs.**
`docs/area-contract.md` gains a "First boot" section with the operator's steps,
and states that a pane's shell starts with no startup file.
The overview's area entry and the `reedengine`, `shuttleengine` and `claudeengine` package docs follow.

## Design decisions

- **The pane shell skips its startup files rather than reading `~/.bashrc`.**
  A read grant on the rc file would be partial, since rc files source more files from the home folder,
  and an rc file commonly exports tokens the area's environment allow-list keeps out on purpose.
- **The login step is named, not wrapped in a new verb.**
  `lym claude login` already exports the account's directory, and inside an area that is the area's directory.
  `lym reed attach` already reaches a shell of the area from the host.
  A new verb would need a terminal handed across the supervisor, which none of its verbs does today.
- **The seed lives in `accountLaunch`.**
  It is the one place every launch path passes through, fresh, resume, switch, renew and the operator's own session.
  Readers that resolve a directory through it inside an area may write the seed too.
  That write happens once per directory and only sets the one key.
- **The setup way forward is an optional interface.**
  Only Claude classifies a setup screen, so the Codex engine and the test doubles of `Engine` stay as they are.
- `internal/shuttleengine/wait.go` and `run.go` sit at their file-length ratchet entries.
  Their edits are line-neutral, offset by merging comment lines, and the new error type lives in `startupsetup.go`.
- The theme picker fixture `testdata/pane-first-run-theme.txt` is the recorded capture from the failing start, with the host's paths replaced.
  The login method picker row is rebuilt from Claude Code's screen, not recorded, and is marked so.

## Tests

- `TestPrepare_ExportsTheResolvedAccount`: the area rows run on a temp area with its own logins and assert the seeded `.claude.json`.
  A new row pins that an area account with a host login but none in its area directory is refused, naming the login step in the area.
- `TestMarkOnboardingDone`: other keys kept, a false key set true, a file that already sets it left byte for byte.
- `TestSetupWayForward`: the step outside an area, inside one, and with no account record.
- `TestStartup_Classification`: the recorded theme picker and the login picker classify as `StartupSetup`, and quoted prose above the input box stays ready.
- `TestStartup_DiedStartLaunchesAgain`: a setup screen ends the start at its first probe with no sleep, is not relaunched, and its error names the screen and the engine's step.
- `TestPinGeometryOptionsLocked`: an area session pins each shell's no-startup-file flag, and a session outside an area pins the bare shell.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
