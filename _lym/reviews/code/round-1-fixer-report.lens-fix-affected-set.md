```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set lens. I reran the searches for F1 (relaunch sites), F3 (login literals) and F5 (no-startup-file claims).

**Finding 1 — MEDIUM (F1).** The setup-screen exclusion reaches only the sites that read the raw error. Sites that read the flattened `Result` still treat a setup-screen start as a transient start failure.
- Changed text: `ErrSetupScreen` exclusions in `internal/shedtransient/shedtransient.go`, `internal/burlerengine/fix.go:333`, `internal/burlerengine/review.go:280` and `internal/landingshed/fixerrun.go:338`.
- `internal/shuttleengine/run.go:1258` (`RunGated`) turns any error matching `ErrNotStarted`, a setup-screen error included, into `result.NotStarted = true` with `StartError` set and a nil error. The `ErrSetupScreen` sentinel is lost at that point.
- These consumers then rebuild an error wrapping `ErrNotStarted` from the flag, which `shedtransient.Class` maps to `TransientAgentStart` (relaunch within the driver's bound):
  - `internal/shedadapters/bouncer.go:1057-1060` (`judgeDiedError`)
  - `internal/shedadapters/multillm.go:216-220` and `:309`
  - `internal/shedadapters/burlerreview.go:488` and `:494`
  - `internal/shedadapters/burlerfix.go:344`
- `internal/landingshed/fixerrun.go:339` (`runErr == nil && result.Chair.NotStarted`) also still marks `TransientAgentStart`.
- Whichever of these a setup-screen start reaches through `Result.NotStarted` is still relaunched, so the premise of F1 holds only for the direct-error paths.
- A fix would carry a setup-screen flag on `Result`, or keep the sentinel through `RunGated`, and exclude it at each of those sites.

**Finding 2 — LOW (F3).** One login literal was left that bypasses `loginStep`.
- `internal/shuttleengine/claudeengine/accountrow.go:343` builds a refusal containing "log in with `lym claude login %s`" directly.
- Inside an area it omits the area-shell step, the same defect F3 fixed at `accountverbs.go:119`.

**F5 — no findings.** Claims about startup files appear only in `windowsize.go`, `reedengine/doc.go`, `docs/area-contract.md` and `docs/overview.md`, and all four were narrowed.

Throwaway repositories created: none.

Tool calls:
1. `sed` of `run.go:1245-1265` plus a grep of non-test `ErrNotStarted` uses: my context lacked the `RunGated` conversion and the full consumer set.
2. grep of non-test `claude login` literals plus a grep for startup-file claims: my context lacked the F3 and F5 site sets.
