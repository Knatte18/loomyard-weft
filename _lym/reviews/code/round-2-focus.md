---
round: 2
focus:
  - "Where a setup-screen start error (`setupScreenError` in internal/shuttleengine/startupsetup.go, unwrapping to `ErrNotStarted`) is classed by `shedtransient.Class` in internal/shedtransient/shedtransient.go, and by the other callers that relaunch on `ErrNotStarted` (burlerengine/fix.go, burlerengine/review.go, landingshed/fixerrun.go): is any step relaunched onto the same first-run or login screen, against the doc claim that such a start is never launched again?"
  - "In `setupScreenShown` (internal/shuttleengine/claudeengine/startup.go), `StartupSetup` ends a start with no retry: does the classification rest on layout evidence beyond a heading needle, and does a capture with no input box drawn that quotes a heading still classify as ready or pending?"
  - "In `shellOptionArgvs` (internal/reedengine/windowsize.go), does the no-startup-file claim in the code docs and docs/area-contract.md hold for each shell with a `noStartupFileFlags` entry, given tmux runs `default-command` through `default-shell -c`?"
  - "In `markOnboardingDone` (internal/shuttleengine/claudeengine/accountenv.go), what happens for an empty or malformed `.claude.json` and for a missing config directory: does the error name a way forward, is the file left unwritten, and is the directory mode the one `RegisterAccount` uses?"
---

Focus restates the open questions of the judged round as places to look, with no pre-stated verdict.
