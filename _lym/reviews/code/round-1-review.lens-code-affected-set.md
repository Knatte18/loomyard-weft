```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches.

**Per change: the affected set and whether it's covered**

1. **New envelope kind `paused` (`shedrun.StartPausedKind`), emitted by `refuseRestart`.**
   - Producer sites: `start.go:546`, `start.go:628` and `resume.go:342`, all through `refuseRestart`. Covered.
   - Consumer: `childSpawnError` (`wire.go:547-551`). Covered.
   - Tests: the four loomcli tests whose refusal now carries a kind (`parkwait_test` ×2, `pausehold_test`, `resume_test`). Covered.
   - Doc: `docs/overview.md:1180-1184` lists the start and resume refusal kinds (`driver_not_parked`, `merge_in_progress`). The diff doesn't add `paused` there. Not covered (F-A1).
   - Other routes where a covering pause refuses a start or resume: `driverresume.go:107-109`, which `start.go:420-426` and `resume.go:187` reach, emits a refusal with no kind. Not covered (F-A2).
2. **New status field `refusal` (`Status.Refusal`).**
   - Writers: `run.go` `persistMarked` (all three wrappers), `goto.go` (Goto, Relaunch) and `failedstop.go`. Covered.
   - `shedrun/intents.go` writes only cancel intent and pause intent, and leaves the field as is. Acceptable: the state becomes `cancelled`, not failed.
   - Readers: `dobbyreads.go` only. `sheddriver` `stopFromStatus` (`driverules.go:155-170`), `arbiterstop.CheckStop` and `loomcli/halt.go:120-137` copy `Transient` but not `Refusal`. Acceptable: none of them needs the kind.
   - Spec: `contracts/specs/loom-status-spec.md` defers Shed's fields to the shedengine package doc, which the diff updates (`doc.go:118-123`). Covered.
   - `pattern/PATTERN-shed-driver.md:101` lists the error-envelope keys (`transient`); `refusal` is a status field, not an envelope key. Not affected.
3. **`persistMarked` signature change.** All callers are in `run.go`, and all are updated. Covered.
4. **New `shedengine/refusal.go` mark.** The package doc's mark section was added. PATTERN-shed-driver names only the transient mark as closed in shedengine; no PATTERN entry declares the refusal mark, and the rubric's directive declares no PATTERN changes. No finding.
5. **`RunView.PauseRefusal` and the `handedBackByPause` rule.** The dobby package doc was updated (`doc.go:57-62`). Covered.
6. **Commit messages.** The range carries no `Pattern-Departure:` or `Loosened-Check:` trailers. The `Root-Cause:` trailer is on `3c53a7b02`.

**Findings**

- **F-A1** — LOW, `consistency`, `docs/overview.md:1180-1184`
  - Summary: the overview enumerates the retryable and non-retryable refusal kinds of `lym loom start` and `resume`, but not the new `paused` kind the diff adds to both verbs.
  - Evidence: `docs/overview.md:1180`, `:1184`; `internal/shedrun/paths.go:145-149` (diff).
- **F-A2** — MEDIUM, `design`, `internal/loomcli/start.go:420-426` and `internal/loomcli/driverresume.go:107-109`
  - Summary: a second route refuses because a pause covers the run, and it still emits no kind. This is the parked-driver resume whose pane send fails with `shuttleengine.PausedError` ("the driver's pane is held by a pause"). `start.go:426` writes it through `output.Err` with no kind. So batten's `childSpawnError` doesn't mark it `RefusalPause`, and the failed Run-Shed status it leaves is not handed back at the lift.
  - Batten's child start (`--no-wait`) takes this branch for a parked driver.
  - Evidence: `driverresume.go:107-109`, `start.go:420-426`, `resume.go:187`.
  - The other kindless pause refusal, `shuttleengine/open.go:93` (session open), is the case `summary.md` lists under "To check by hand"; it is not counted again here.

**Tool calls**
1. grep of docs and specs for the start-refusal kinds, and of Go for consumers of those kinds: the manifest held no doc that enumerates envelope kinds.
2. grep of the shedengine doc and pattern backgrounds for status-field and transient rules: the manifest held no pattern background text.
3. grep for other `CoveredError` sites and readers of `.Transient`: needed to find every pause refusal route and every status copier.
4. Read of `docs/overview.md:1172-1192` and `driverresume.go:85-125`: the kind list and the driver-resume pause refusal were outside the manifest.
5. grep of where `resumeParkedDriver`'s error is emitted in `start.go` and `resume.go`: needed to see whether that refusal carries a kind.
