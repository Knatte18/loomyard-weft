---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:28
    summary: The blast radius names parentlock alone, but ProcessAlive also decides landing-queue entries, fabric move records, wait records and pause records in other packages.
    fix: "In `_lym/landing/summary.md`, change the line `**Blast radius:** parentlock` to `**Blast radius:** landing`. A wrong liveness answer lets two runs land on one parent or stalls the landing queue, and both the parent lock and the landing queue (`internal/landingqueue/queue.go:222`) judge their records through `ProcessAlive`. Leave the `**Door:** two-way` line as it is."
    origin: handler
---

### [LOW] The blast radius covers less than the change can break

**Location:** `_lym/landing/summary.md:28`

**Issue:** The change description's `## Merge danger` section sets `**Blast radius:** parentlock`.
`ProcessAlive` is the liveness test for records outside the package too:

- `landingqueue` uses it as its default `Alive` (`internal/landingqueue/queue.go:222`);
- `fabricengine` uses it for move records (`internal/fabricengine/moverecord.go:75`);
- `loomcli`, `battencli`, `hibernatecli`, `tendercli`, `orchcli` and `pairteardown` use it for wait and pause records.

If the new check were wrong, the landing path would break, not one package alone.
The two-way door is correct: the diff changes no record format, deletes no data and pushes nothing.

## Rejected

- Windows recycled-pid case left unaddressed (focus entry 2): not a defect. The Goal describes the Windows case, but its only fix instruction is "Fix in one line: check `proc.IsRunning` in place of `proc.IsAlive`". On Windows `IsRunning` equals `IsAlive` (`internal/proc/proc_windows.go:55-57`), so nothing gets worse there, and the change description records why Windows is left as it is.
- Callers that depend on a zombie reading as live (focus entry 1): none found. Every caller judges a record written by another process, and a zombie owner has already exited and holds nothing.
- Reliability, parallelism and tier of the new test (focus entry 3): no defect.
  - `waitid(P_PID, WEXITED|WNOWAIT)` returns only once the child is a zombie, so no polling or timing is involved.
  - It waits on its own pid alone, so `t.Parallel` races nothing.
  - It spawns `sleep`, so tier 1 is the lowest tier `PATTERN-test-speed` allows.
- Duplication of `proc`'s `TestIsRunning` (focus entry 4): not redundant. `TestIsRunning` pins `IsRunning` alone. The new test pins the regression in `ProcessAlive`: its choice of liveness probe and its start-time comparison for a zombie. This bug broke before, which earns its own test.
- Doc wording and the `Root-Cause:` trailer (focus entry 5): no defect. `doc.go` and the `ProcessAlive` comment state the zombie rule accurately. The trailer names the defect the diff removes: a signal-0 check that a zombie passes.
