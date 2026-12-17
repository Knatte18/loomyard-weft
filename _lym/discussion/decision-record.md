## Goal

```markdown
## Problem

A Windows farm machine serves only while the setup script's `lymfarm SSH` keeper window is open (`internal/gatecli/farmssh.go`, the Windows batch script).
Closing that window or a reboot leaves the farm down until the operator runs the script again,
since nothing starts the WSL keeper at boot and the port proxy points at WSL's address of the last run,
which changes at every WSL start.
The farm server itself needs no step: a gate call that may send tier runs to the farm starts it over SSH, at most once a minute,
and sshd starts with the distribution under systemd.

## Change

- The Windows setup script registers a Task Scheduler task that runs at startup, whether or not a user is logged on,
  and replaces the keeper window: it keeps WSL up and points the port proxy and firewall rule at WSL's current address.
- A rerun of the script updates that task in place and stops an old keeper window, so one keeper runs.
- The script's closing line and `docs/gate-farm.md` say the farm comes back after a reboot with no window,
  and drop the text saying nothing starts it at boot.
- A machine whose disk asks for a PIN at boot still needs the operator at the keyboard; the docs say so in one line.

## Tests

Extend the existing render test of the Windows setup script in `internal/gatecli` with the task's registration and the proxy step;
no new test file.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - boot-restart-claim-unverified-under-s4u (class scope, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-f717e5 -->
- Ruled by arbiter on 2026-12-17, on finding F3, at round 1 at Code-Bouncer of run farm-boot-restart: Accept the boot claim without a Windows run, and keep the sentences that say the farm comes back after a reboot, in the docs, the comments and the script's Ready line, since the board entry asks for them. The fixer makes one edit, in docs/gate-farm.md right after the sentence that names \`%ProgramData%\lymfarm\keeper.log\`: say that, should the farm not answer after a reboot, the operator reads that log, and that where it shows \`wsl.exe\` does not start with no one logged on, the task \`lymfarm SSH\` may need to run with the account's stored password, set in Task Scheduler, which a later run of the setup script sets back. This ruling replaces the finding's "The fixer makes neither change on its own". Keep the "To check by hand" section of the change description, which says the script was not run on Windows.
  Follow-up work outside the run, filed as the board note farm-boot-restar-followup-f717e5 (Check on a Windows farm machine that the farm comes back after a reboot with no one logged on).
<!-- /lym:ruling arbiter-r1-f717e5 -->
