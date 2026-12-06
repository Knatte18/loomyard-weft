# Area first boot: seed Claude onboarding, name the login step

On a fresh area hub, `lym area start` succeeded and `lym beam start` inside it failed with "the provider never became ready ... outcome died".
The area keeps its own Claude config directories under the hub, so a first session met Claude's theme picker and had no login.
Its pane shell also read `~/.bashrc`, which the area does not grant, and printed a permission error.
Nothing named the operator's step.
After this change `lym beam start` on a fresh area hub either brings the session up or stops with the one step to take.

## What changes

- **Onboarding is seeded.**
  `claudeengine` sets `hasCompletedOnboarding` to `true` in `.claude.json` of the area's account directory when a session launches there.
  It creates the directory at `0o700`, keeps every other key of an existing file, and leaves a file that already holds the key untouched.
  A file that is not valid JSON is refused, naming the file and the step that repairs it.
  Nothing writes under the host's `~/.claude*`.
- **The login step is named.**
  Inside an area the account's login lives in the area's own directory, which `registeredAccounts` and the login checks now read.
  Every refusal for an account without a login now names `lym claude login <account>` run in a shell of the area, which `lym reed attach` opens from a host shell in the worktree.
  Outside an area the refusals read as before.
- **A setup screen ends the start with its own error.**
  `claudeengine.Startup` recognises Claude's theme picker and login method picker and returns the new `shuttleengine.StartupSetup`.
  The start then ends at once, and its error matches the new `ErrSetupScreen` as well as `ErrNotStarted`.
  Its text names the screen and, through the new `SetupScreenGuide` interface, the engine's way forward, in place of "the provider never became ready".
  Such a start is never relaunched, and `shedtransient.Class` treats it as no transient.
  `Result.SetupScreen` and `seatengine.SeatResult.SetupScreen` carry the fact to callers that rebuild the error.
- **The pane shell skips its startup file in an area.**
  `reedengine` pins the pane's `default-command` to the shell with `--norc` (bash), `--no-rcs` (zsh) or `--no-config` (fish) when the hub runs in a closed area.
  This was chosen over granting read on the home folder, because that folder is not granted and a startup file may export a token the area keeps out.
  tmux starts the line through the shell with `-c`: bash reads no startup file there unless `BASH_ENV` names one, zsh still reads `~/.zshenv`, and fish its `config.fish`.
- **Docs.**
  `docs/area-contract.md` gains a "First boot" section with the operator's steps and the shell-startup note.
  `docs/overview.md` and the `claudeengine`, `shuttleengine` and `reedengine` package docs are updated to match.

## Design decisions

- The narrower design: seed onboarding in code, and name the login step instead of adding a login verb, since `lym claude login` already exists and only needs a shell inside the area.
- The setup-screen check counts a heading only below the last input-box rule and only with a selection caret beneath it, so an agent transcript that quotes "choose the text style" is not mistaken for the screen.
  A fixture capture of the theme picker, `testdata/pane-first-run-theme.txt`, pins it.
- The classification lives in the provider adapter; `shuttleengine` holds only the generic state, error and guide interface.

## To check

- No run on a real fresh area hub was done: first boot from `lym area start` through the login steps to `lym beam start` is untested end to end.
- The shed's start-failure paths (`gatefixer`, `landingshed`, `shedadapters`, `burlerengine`) keep `ErrSetupScreen` on the error they pass on, and `shedtransient.Class` returns no class for it.
  The shed driver's own retry bound is unchanged by this diff, so a setup-screen start there is worth one manual try on a fresh area hub.

## Merge danger

**Door:** two-way
**Blast radius:** area
