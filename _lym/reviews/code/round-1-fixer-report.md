---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Fixer-report, round 1

## Changes

- **F1** — `recordLaunchLogin` now takes the `launchedAccount`, reads the token from its login directory, and records the digest with no expiry for a confined launch.
  `rememberHeldLogin` takes a `confined` flag that drops the expiry, and `RenewLogin` passes it from `renewalAccount`, so a renewal does not put the real token's expiry back into the record.
  A second refusal of an unchanged real token now reaches the refused-again error.
  Tests:
  - A `confined` field and two rows in `TestClaude_RenewLogin`: a confined run refused twice on an unchanged real login, and a confined run whose renewal succeeds.
  - Every confined row asserts `HeldLoginExpiry` answers `known=false`.
  - `TestPrepare_AConfinedLaunchRunsOnTheConfinedConfigDirectory` asserts `login-held.json` holds the real token's digest and no expiry.
  - The stale `heldLoginFileName` comment is updated.
  `OpenLaunch` records no held login of its own; `recordLaunchLogin` has the one production caller in `Prepare`.
- **F2** — `docs/overview.md` says the switch starts `lym claude run` under tenter on the confined config directory, and `lym claude login` always starts outside it.
- **F3** — `_lym/landing/summary.md` now says `**Door:** one-way`; `lym loom validate-description` answers `ok: true`.
  The file lies under `_lym`, so it is not committed by this round.
- **F4** — `launchWithTenter` takes the `confined` value its caller got from `launchConfined` (`prepareLaunch`, `relaunchForReprompt`, `Open` pass `spec.Confined`) and wraps exactly when it is set.
  With it unset, the warning and the `RequireTenter` refusal fire only when the switch is on and no tenter is found.
  A shared `tentingSwitchOn` reads the switch, and logs a failed read only on the path that reads it for that warning.
- **F5** — `PATTERN-tent-git-writes.md` drops `lym claude login` from the unplaced-session example.
- **F6** — the `Prepare` and `OpenLaunch` doc comments say the plugin tree and settings are guarded, and the credentials only when the session runs on the account's own directory.
- **F7** — `loginreplaced.go` header and `DeathCauseLoginReplaced` comment use the past tense of the read-only login policy; `ErrAgentDiedOnLoginReplaced` is unchanged.
- **F8** — `PATTERN-lym-files.md` Machine-wide state gains the `lymdirs.ClaudeTentConfigDirName` bullet.

Red-checks, each run through `lym gate test --tier 0` and restored, with `git diff` empty afterwards:
- `TestClaude_RenewLogin/AConfinedRunsLoginRefusedAgainWhoseRealTokenIsUnchangedIsNotRenewed`: with `recordLaunchLogin` reading `ConfigDir`, it failed on `error = <nil>; want an error true`.
- `TestPrepare_AConfinedLaunchRunsOnTheConfinedConfigDirectory`: failed on the held-login assertion with the same break, which recorded the stand-in's digest and expiry.
- `TestClaude_RenewLogin/AConfinedRunsRenewedLoginIsRecordedWithNoExpiry` and the confined refused-again row: with `rememberHeldLogin` keeping the expiry, both failed on `want a confined run to record no expiry`.

## Self-check

- fix-code-correctness, MEDIUM: the `!confined` branch of `launchWithTenter` warned and refused on the switch alone — fixed, now also requires no tenter found.
- fix-code-correctness, LOW: `relaunchForReprompt` decides confinement twice, through `checkResume` and `spec.Confined` — deferred, see below.
- fix-code-correctness, LOW: a failed switch read warned twice per launch — fixed, `tentingSwitchOn` logs it only on the warning path.
- fix-code-consistency, LOW: the second switch read in the `!confined` branch — fixed with the first finding above.
- fix-code-consistency, LOW: stale `heldLoginFileName` comment — fixed.
- fix-proposal, MEDIUM: `RenewLogin` re-recorded the real token's expiry for a confined run — fixed, with the two test rows above.
- fix-proposal, LOW: false warning or refusal from the second switch read — fixed with the first finding above.
- fix-proposal, LOW: repeated warning on a failed switch read — fixed with the third finding above.

All three forks returned a report; each is saved as `round-1-fixer-report.lens-<lens>.md` beside this file.

## Disputed

None.

## Deferred

- **Fork finding, fix-code-correctness LOW (`relaunchForReprompt` and `checkResume` decide confinement twice).**
  `checkResume` calls `launchConfined()` itself and has four callers (`relaunch.go`, `run.go`, `crashresume.go`, `accountrelaunch.go`), none of which F4 names.
  This round's change did not introduce it, and closing it means changing `checkResume`'s signature across those callers.
  A decision from the run's parent on widening F4's scope to them would close it.

## Rulings

None.
