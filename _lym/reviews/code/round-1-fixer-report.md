---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Made as proposed, with two changes. An opened session whose launch recorded no account (a Codex open, whose OpenLaunch ignores the session directory) takes the fresh-launch account instead of refusing through launchedTentAccount, since that refusal's way forward cannot be carried out for it. A code run's name lookup also skips opened sessions whose exit marker is written, because reed reuses role names."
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
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Round 1 fixer report

## Changes

- **F1**: `Runner.Open` records the strand's guid, name and open time in `strand.json` in the session directory.
  A record that cannot be written is logged and the session stays open.
  A revival (by guid) and a code run (by name) with no run record look there before the fresh-launch account.
  Unverified fact of the finding: I found no hub `_tenter/grants.yaml` to read, so whether the policy grants any account directory beyond `account_dir` stays unread.
  The change does not depend on it.
- **F3**: the missing-account refusal's way forward names no engine's verb.
- **F4**: the name lookup skips a run directory with no `run.json` without counting it as unreadable.
- **F5**: `launchConfigDir` and `unboundAccount` take `takeReadings`; `NextTentAccount` passes false, the launch and resume paths true.
  Unverified fact of the finding: whether the usage request can reach its host from inside a tent was not read; the read now sends none.
- **F6**: `account_dir` is in the package doc's placeholder list.
- **F7**: the `engineFor` error in `TentingChanged` is wrapped with the strand.
- **F8**: the change description's blast radius is `tenting`, and its account text matches F1 and F5.
  `lym loom validate-description` passes.
- **F9**: the `CodeRunConfinement` doc line parses.
- **F10**: `accountRegisterAnyCommand` holds the verb, used at every claudeengine refusal that spelled it with `<n>`, not only the two the finding named.

Gate: `lym gate test` on `internal/shuttleengine`, `internal/shuttleengine/claudeengine` and `internal/tenting` passed in tier 0 after the last change.

Red-checks, tier 0:

- `TestRunner_StartsSessionsInTenter/OpenRunsTheSessionInTenterAndEndsItsStrandOutside`: failed with the record write removed (got the fresh-launch account).
- `TestTentAccount/ARevivalOfAnOpenedSessionRunsOnTheAccountItOpenedOn`: failed with the guid match broken (line carried the default account).
- `TestTentAccount/ACodeRunFromAnOpenedSessionRunsOnTheAccountTheStillOpenOneOpenedOn`: failed with the exit-marker filter removed (launch names no account), and again with F4's skip reverted (unreadable-record refusal).
- `TestTentAccount/ARevivalOfAnOpenedSessionThatRecordedNoAccountRunsOnTheAccountALaunchTakesNow`: failed with the fallback removed (no-account refusal).

F5 has no test: no existing test asserted the reading, and the finding is no coverage gap.

## Self-check

- fix-code-correctness, MEDIUM, opened Codex session now refuses: fixed (fallback to the fresh-launch account).
- fix-code-correctness, LOW, a removed opened session still counts as open: fixed-differently.
  The docs and change description now state the bound.
  No liveness check was added, so a later strand reusing the name, which shuttle neither ran nor opened, can still take the dead session's account.
  Closing that needs reed's state read from the code run.
- fix-code-consistency, MEDIUM, claudeengine doc says every judgment takes a reading: fixed.
- fix-code-consistency, MEDIUM, opened Codex session now refuses: fixed (merged with the first line).
- fix-proposal, MEDIUM, a removed opened session still counts as open: fixed-differently (merged with the second line).
- fix-proposal, LOW, opened Codex session now refuses: fixed (merged with the first line).
- fix-proposal, LOW, docs say the pick is the one a launch takes now: fixed.
- fix-proposal, LOW, doubled "and" in the placeholder list: fixed.

## Disputed

## Deferred

## Rulings
