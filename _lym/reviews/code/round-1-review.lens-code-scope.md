```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the Goal points of the decision record, and each Goal point back to a change.

**Changes in the diff**
- **C1:** `sources.yaml:31` sets `command` to `cat /proc/sys/kernel/osrelease`. Traces to G2.
- **C2:** `sources.yaml` drops the line `note: Rebuilt, not recorded; …` (diff line 15). Traces to G4.
- **C3:** `sources.yaml:32` appends `, recorded as user henri` to `machine`. Traces to no Goal point, and no traced change forces it. The commit carries no `Pattern-Departure:` trailer.

**Goal points (decision record `## Goal`, `## Change`)**
- **G1: keep `septim-osrelease` unchanged.** Kept. `git diff --stat` shows only `sources.yaml` changed. The file is 33 bytes, `6.6.87.2-microsoft-standard-WSL2\n`, matching the recording in `## Recorded on Septim`.
- **G2: `command` set to `cat /proc/sys/kernel/osrelease`.** Built by C1.
- **G3: `date` set to 2026-12-19.** It was already 2026-12-19 at the base (diff context line 13), so it holds with no change needed.
- **G4: drop the rebuilt note.** Built by C2.
- **Added after Discussion entries:** none in the record.

**Findings**

1. **LOW** · class `scope` · `lymnet/testkit/farmkit/probes/sources.yaml:32`
   - **Summary:** the `machine` value gains `, recorded as user henri`, an edit the amended board entry does not ask for. Its `## Change` names only `command`, `date` and dropping the note.
   - **Evidence:**
     - `_lym/discussion/decision-record.md:15-17` lists the change.
     - Diff lines 11-12 show the edit.
     - `_lym/landing/summary.md:9` admits the edit as matching "the other Septim entries".
   - **Mitigation:** the facts are true. `decision-record.md:9` records the command as `wsl -u henri -- …`, and naming the user helps the source line in the way PATTERN-test-stand-ins asks.
   - **Fix:** either revert to `machine: Septim, in its WSL2 distribution Ubuntu 24.04.5 LTS`, or keep it if the handler judges it part of naming the recording's source as PATTERN-test-stand-ins requires.

Tool calls: none. Context already held the diff, the decision record, the summary, `sources.yaml` and the file's bytes.

Throwaway repositories created: none.
