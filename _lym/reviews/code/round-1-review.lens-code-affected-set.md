```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set — I checked what the diff forces outside the lines it touches.

**Affected set, per change**

- **`Request.OtherBoltDirs` / `RetileRequest.OtherBoltDirs` (new fields).**
  - Every builder of a `kwinplace.Request` passes it: only `placementRequest` builds one (`internal/reedcli/placewindowchild.go:193-205`).
  - Every builder of a `RetileRequest` passes it: `retileFlow` does (`internal/reedcli/retile.go:100-105`), and both `retile` and `watch-window` go through `retileFlow` (`watchwindowchild.go:91`).
  - The test helper `retileRequest` passes it (`watch_test.go:20-31`). `retileWithin` was refactored to call that helper. Its nil-mode default moved with it, and no assertion was loosened.
  - The integration test that calls `placementRequest` (`placewindowchild_integration_test.go:249`) now also reads the user's record of hubs. It stays hermetic, because `tmuxkit.Main` points `XDG_STATE_HOME` at a temporary directory (`tmuxkit.go:543`). Covered.
- **`hubWindowIDs` signature, from `(snap, places)` to `(snap, places, others)`.** Both callers are updated: `Retile` (`retile.go:155`) and `Regrid` (`watch.go:119`). The `hub` map flows on to `planRetile`, `otherWindows`, `gridOrder` and `putBack`, and their doc comments were updated (`retile.go:209-210, 296, 390-391, 403`). Covered, apart from the naming NIT below.
- **`PlanInput.OtherHubs` and `hubWindowsOn`.** `Plan` is the only caller (`planner.go:188`).
  - `targetOrder` gives no order key to another hub's windows, so they sort as they stand after the homed windows (`planner.go:261-289`). That matches the docs.
  - `reportUpdateFrom` still records only windows the own hub's `places` names (`flow.go:461-476`). So another hub's window is never written into this hub's places, which is correct.
  - The `Plan` doc was updated (`planner.go:148-149`). Covered.
- **Which windows count, as the docs describe it.**
  - `kwinplace/doc.go` was updated in all three paragraphs.
  - The `retile` help text in reedcli and `reedcli/doc.go` were updated.
  - `docs/overview.md:359` makes no claim about which windows count.
  - `PATTERN-daemon-wakeups.md:115-119` covers only the wait cadence, which the diff leaves alone.
  - The first sentence of the `Regrid` doc was left unchanged and is now inaccurate; see finding 1.
- **Commit messages.**
  - The `Root-Cause:` trailer on `75fd33ead` names the defect the diff removes: the two matchers read only the own places file.
  - No `Pattern-Departure:` or `Loosened-Check:` trailer was needed.
  - There is no stencil change.
  - No PATTERN changes were declared, so none had to land.

**Findings**

1. **LOW, consistency** — `internal/kwinplace/watch.go:54-55`
   - The unchanged first sentence of the `Regrid` doc says the grid is built "around the windows of the hub that sit on it, so the grid takes as many zones as they are".
   - After the diff, the grid also gives a zone to each window another hub remembers (`watch.go:119` → `gridOrder` → `otherWindows`). So "as many zones as they are" now undercounts. Lines 58-59 of the same comment, added by the diff, contradict it.
   - Evidence: `watch.go:54-59`, `retile.go:392-399`.
2. **NIT, consistency** — `internal/kwinplace/retile.go:281` (`hubWindowIDs`, parameter `hub`) and `planner.go:212` (`hubWindowsOn`)
   - These names still say "hub" while they now cover every hub's windows on the machine.
   - The doc comments were rewritten to explain this, but the names now misdescribe what they return. The `scribe:code-quality` naming rule asks a name to encode its output.
   - Evidence: `retile.go:279-291`, `planner.go:209-227`.

**Tool calls**

1. A grep for comments and docs that describe "hub's windows" or "no hub" across `internal`, `docs` and `cmd`, and the docs naming kwinplace or retile. The manifest held only the diff's own files.
2. A grep of `PATTERN-daemon-wakeups.md` for kwinplace mentions, and of the reedcli tests for state-dir isolation. This checked whether the new registry read in `placementRequest` leaks into the integration test; the manifest lacked both.
3. A read of `internal/reedcli/testmain_test.go` and of the `tmuxkit` `XDG_STATE_HOME` setup. This confirmed the reedcli tests run under a temporary state directory; the manifest lacked it.
