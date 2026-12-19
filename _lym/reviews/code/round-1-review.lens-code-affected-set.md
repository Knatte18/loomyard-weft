```yaml
lens: code-affected-set
outcome: reported
```

I checked what lowering `reexecHoldBound` (`reexechold.go:17`) from 5 to 4 minutes forces outside the changed lines. **Nothing outside the diff is left wrong: no findings.**

**Per change, the affected set I found and whether it is covered:**

1. **The constant itself** (`internal/dobbyengine/reexechold.go:17`, 5 → 4 minutes).
   - Readers: `holdsPassesForReexec`, at `reexechold.go:41` (the hold-start log line) and `reexechold.go:43` (the bound comparison). Both read the constant, so they follow it. Covered.
   - Package doc: `internal/dobbyengine/doc.go:49-50` says only "A hold lasts a fixed bound at most" and names no value. Covered, nothing stale.
   - Other docs and rules: I searched `docs/`, `pattern/`, `PATTERN.md`, `internal/beamcli` and `internal/dobbyengine` for `reexecHoldBound`, "five minutes", `5m0s` and "5 min" near hold or re-exec wording. Nothing names the hold bound. `pattern/PATTERN-daemon-wakeups.md:124,222` describe the binary check, not the bound's value. Covered.
   - Wiring: `internal/beamcli/dobbydeps.go:458` wires `BinaryReplaced` and does not depend on the bound's value. Covered.
2. **The hold log message**, which now renders `4m0s`.
   - Readers: only the two hold subtests in `internal/dobbyengine/passes_test.go:750,798-801`, both updated in the diff. No other test or fixture asserts `5m0s`. Covered.
3. **The new comment** at `reexechold.go:15-16`.
   - It is a doc comment on an unexported constant, so nothing else reads it. Whether its claim holds is the handler's subject.

**Repository rules and commit message:**
- The directive declares no PATTERN changes, so there is nothing to check under "Declared PATTERN changes landed".
- Commit `f5b6f279e` carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed: the change departs from no entry, loosens no check and fixes no bug.
- No stencil changed, and the diff touches no PATTERN entry's subject.

No throwaway repositories were created.

Tool calls:
- grep for the old bound's value across `docs`, `pattern`, `PATTERN.md`, `internal/dobbyengine` and `internal/beamcli`: my context had no search for stale mentions of five minutes.
- grep for hold and replaced-binary wording in the docs, pattern files and beamcli: to find descriptions of the hold my context had not read.
- `sed` of `internal/dobbyengine/doc.go:45-56`: to see whether the package doc states the bound's value.
