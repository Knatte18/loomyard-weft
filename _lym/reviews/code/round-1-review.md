---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/doc.go:497
    summary: "The package doc now says a pid of another PID namespace means nothing to the reader, but its resume-check and SessionHolder passage does not say that both still look that pid up and find no holder for a live confined session."
    fix: "In internal/shuttleengine/claudeengine/doc.go, right after the line `// SessionHolder names the live pid holding a session by the same rule.`, add two comment lines: `// Bound: both look the pid up in the reader's own PID namespace,` and `// so a live session registered in another namespace reads as held by no process.` Change no code: the registries keep entries of confined sessions that have ended, so refusing on every entry of another namespace would block valid resumes."
---

The diff fixes the reported defect at its cause, and nothing in it blocks.

## Focus questions settled

- **Root cause:** borne out.
  Real registry files on this machine hold confined entries such as pid 24 with `pidDomain` `linux:<machine id>:pid:[4026532970]`, while unconfined entries and this host's `/proc/self/ns/pid` name `pid:[4026531836]`.
  The host lookup of such a pid finds no process or an unrelated one.
- **Symptoms:** an unproven liveness settles nothing in `settle`, so the session keeps its turn state.
  A writer waiting at its turn end reads `idle-stalled`, which `judgeReadiness` lets through, and creel delivers through that reading.
  `lym tender revive` still skips it, since it acts on API-error stalls only.
  `lym loom resume` still answers that the run is running, which is right for a live session.
  The goal's first alternative is met, so its second needs no change.
- **A confined session whose process is gone:** it keeps its last turn state from outside unless a process-ending session end was recorded.
  The wait loop loses nothing: its dead proof needs an earlier alive reading, which a confined session never gave from outside, and its session-end proof needs only a process not read alive.
  The change description states this bound.
- **Holder checks:** `liveHolder` and its callers answer as they did before the diff.
  From outside, `CheckResume` and `SessionHolder` find no holder for a live confined session, so `relaunchForReprompt` and `StopStepRuns` are not protected by them in that case.
  The gap predates the diff, the goal does not ask for its repair, and the change description names it.
  F1 covers the package doc.
- **`pidDomain` format and fallbacks:** the suffix comparison matches every entry read.
  An entry with no `pidDomain` reads as before.
  A confined reader takes an outside entry as unproven.
  A different machine id with the same namespace name reads as local, as before the diff.
- **Test:** both rows of another namespace fail without the fix, the first reading dead and the second alive.
  The mixed case follows from the `sawDoubt` rule that existing `TestProcessLiveness` rows pin.

The liveness, holder and resume-check tests of the two changed packages pass at tier0, and `go vet` is clean on both.

### [LOW] The holder passage of the package doc omits the namespace bound

**Location:** `internal/shuttleengine/claudeengine/doc.go:497`

**Issue:** The diff adds that a pid of another PID namespace "means nothing to the reader" to the prober's passage.
The passage just above says the resume check refuses a session whose entry names a live pid, and that `SessionHolder` follows the same rule.
Both still look the foreign pid up through `liveHolder` (`resume.go:327`) and report no holder for a live confined session, with no warning.
A reader of the package doc would take the new rule to hold for every registry reader.
Only the change description states the difference.

## Rejected

- `lens:code-affected-set`, the code half of its finding (`resume.go:327`, MEDIUM design): the behaviour is unchanged by the diff, outside the goal and disclosed. Leftover confined entries on this machine confirm the stated reason for not refusing on them. Its doc half is kept as F1.
- `lens:code-correctness`, an unreadable own namespace makes a foreign entry count as local (`prober.go:80`, LOW design): it needs a Linux host whose `/proc/self/ns/pid` cannot be read. The doc comment states the fallback, and the reading then equals the one before the diff.
