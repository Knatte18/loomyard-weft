```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fix carried out, F1 and F4 in particular. I made no tool calls.

**MEDIUM — F1: the "no expiry" record is overwritten after the first `RenewLogin` on a confined run**
- Changed text: `recordLaunchLogin` in `loginrenew.go` drops `login.expiresAt` when `launched.LoginDir != ""`.
- The reviewer's premise is that `HeldLoginExpiry` answers `known=false`, so `restartAheadOfLoginExpiry` never acts on a confined session.
- `RenewLogin` still calls `rememberHeldLogin(runDir, before)` (`loginrenew.go:160`) and `rememberHeldLogin(runDir, after)` (`:190`). Both carry the real token's `expiresAt`.
- Concrete case: a confined run's provider refuses its token, and `RenewLogin(again)` succeeds. `login-held.json` now holds the real token's expiry, so `HeldLoginExpiry` returns `known=true` and the ahead-of-expiry restart can act on the confined session.
- The fix keeps the invariant only until the first renewal. The new test pins only the launch-time record, not the record after `RenewLogin`.
- Possible remedy: apply the same drop-the-expiry rule in both `rememberHeldLogin` calls inside `RenewLogin` when the run is confined.

**LOW — F4: the second switch read in the `!confined` branch can give a false refusal or warning**
- Changed text: `launchWithTenter`'s `if !confined { if !r.tentingSwitchOn() ... RequireTenter error / "no lym binary" warning }` in `tenter.go`.
- Concrete case: the switch is off at `launchConfined`, so `confined=false`. It flips on before `launchWithTenter` runs, and a tenter binary is present.
- The `!confined` branch re-reads the switch, which now reads on. It then logs "tenting is on but `<absence>`" even though tenter exists.
- On a `RequireTenter` runner it returns "no session starts" with the wrong cause.
- The launch stays unwrapped on the unconfined directory, which is safe. But the switch is still read twice per launch, and the message is false.
- The fix makes the wrap itself consistent, which was the finding's goal. It does not remove the second read for the warning and refusal decision.
- `launchConfined` now also logs a Warn on a failed switch re-read, through the new `tentingSwitchOn`. The `checkResume` and `prepareLaunch` calls each log it, so one launch can log it more than once. That is noise only.

F2, F3, F5, F6, F7 and F8: no findings. They are text edits that match the code I read.

Throwaway repositories created: none.

Tool calls made: none. My context already held every changed file.
