```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed through lens fix-code-correctness.

**Findings**

1. **MEDIUM** — `internal/shuttleengine/tenter.go`, the `!confined` branch of `launchWithTenter`.
   - **Summary:** The branch treats "switch on and not confined" as "no tenter found". That holds only when the switch is read once. It reads the switch again through `tentingSwitchOn()`.
   - **Input and trace:**
     - The switch is off at `launchConfined()`, so `spec.Confined=false`.
     - It flips on before `launchWithTenter` runs, and a tenter exists.
     - The branch then logs "is on but `tenting.Absence()`, so the session starts without tenter". On a `RequireTenter` runner it returns `tenterRequiredError("no session starts")`.
     - Both are false: the tenter is present, the unconfined launch simply must not be wrapped.
     - The same happens when `launchConfined()` is false because the switch is on and `look()==""`, and the tenter then appears.
   - **Review mismatch:** The review asked to keep the refusal "when the switch is on and no tenter is found". This code refuses on the switch alone.
   - **Fix:** Guard the warning and the refusal with `r.tenter.look() == ""`. Otherwise return `launch` unchanged.
   - **Evidence:** the new `!confined` block in `launchWithTenter` (`if !r.tentingSwitchOn() { return launch, nil }` followed by the `required` and `Warn` lines, with no `look()` check).

2. **LOW** — `internal/shuttleengine/relaunch.go:67` and `internal/shuttleengine/crashresume.go:36`.
   - **Summary:** `relaunchForReprompt` still decides confinement twice.
   - **Detail:** `checkResume` calls `r.launchConfined()` itself, then `spec.Confined = runner.launchConfined()` calls it again. A flip between them makes `CarryTranscript` and `CheckResume` run for one confinement and `Prepare` for the other. This is the same defect F4 names, left in `relaunchForReprompt`. A wider fix would pass the decision into `checkResume`.

3. **LOW** — `internal/shuttleengine/tenter.go`, `tentingSwitchOn`.
   - **Summary:** The "could not be read again" `Warn` now fires in `launchConfined()` and again in the `!confined` branch of `launchWithTenter`.
   - **Detail:** A failing switch read warns twice per launch. `crashresume.go` and `createGoCachesAhead` also read it (the latter without a warning). Cosmetic.

**Checked and correct**
- `recordLaunchLogin`:
  - **Confined input:** it reads `LoginDir`, drops the expiry, and records the real token's digest. A second refusal of an unchanged token then reaches the refused-again error.
  - **Unconfined input:** it is unchanged.
  - **Read failure:** it removes the record, as before.
  - **Caller:** `Prepare` passes `launched`. The only other caller is the test, which was updated.
- `HeldLoginExpiry` returns known=false for a confined run, so `restartAheadOfLoginExpiry` does not act on it. This is as intended.
- `launchWithTenter` callers: `prepareLaunch`, `relaunchForReprompt` and `Open` all pass `spec.Confined`. No other callers or tests reference it.
- Both new test assertions fail with the defect in place, as the fixer's red-check showed.

**Tool calls:** none. My context already held every changed file. No throwaway repositories were created.
