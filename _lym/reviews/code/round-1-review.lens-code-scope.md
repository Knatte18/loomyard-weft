```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to the Goal's points, and every Goal point to a change (lens code-scope).

**Decisions** (the decision record is the only answer key, and it has no `Added after Discussion` entries)
- **G1:** from the host, `SessionHolder` and `CheckResume` must find the live holder of a session registered in another PID namespace, so the resume is refused.
- **G2:** a leftover entry must not block a resume, so not every such entry may read as held.
- **G3 (suggested, "could"):** find the host process whose `/proc/<pid>/ns/pid` matches the entry's `pidDomain` and whose last `NSpid` is the entry's pid.

**Changes to decisions**

| Change | Traces to |
|---|---|
| C1: `proc.PIDInNamespace` and `innermostPID` (`proc_linux.go:77-123`) | G3, in service of G1 |
| C2: Windows `PIDInNamespace` stub (`proc_windows.go:90-93`) | Forced by C1, since `resume.go` compiles on every platform |
| C3: `internal/proc/doc.go:39-40` | Forced by C1 and C2 |
| C4: `liveHolder` translates the pid, and an entry with no match holds nothing (`resume.go:330-348`) | G1, G2, G3 |
| C5: `liveHolder` returns the pid; `checkResumable` and `sessionHolder` return or name the translated one (`resume.go:271-283`, `316-317`) | G1; the entry's own pid would name the wrong host process |
| C6: `registryHoldsLiveEntry` takes the new return shape (`resume.go:225`) | Forced by C5 |
| C7: `claudeengine/doc.go:498-502` | Forced by C4; the old Bound became false |
| C8: `TestClaude_HolderInAnotherPIDNamespace` (`resume_linux_test.go`) | Test of G1 and G2 |

C6 also changes behaviour: `sessionProjectDir` (`transcriptread.go:187`) now sees a live confined session from outside. This follows from the shared helper. It agrees with that function's stated rule that a running session's live entry names its directory, and the change description discloses it. It is not unrequested scope.

**Decisions to changes**
- **G1:** C1, C4, C5; tested by C8's live-session row.
- **G2:** C4; tested by C8's three rows that expect no holder.
- **G3:** C1, C4.

**Not changed, and not a gap:** `processLiveness` (`prober.go:57`) still reads such an entry as unproven. The Goal names only `SessionHolder` and `CheckResume`, and the change description states that the prober is unchanged.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point is built. No commit carries a `Pattern-Departure:` trailer, and no difference from the Goal needs one.

**Tool calls:** none. No throwaway repository created.
