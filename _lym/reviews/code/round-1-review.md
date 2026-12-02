---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/severe.go:159
    summary: The SevereState.Stalls doc comment still says the run keeps at most one stall of its stop or driver, but readRunStall now returns the arbiter, unsettled-halt and settle orch halt stalls of one stop side by side, plus a driver stall.
    fix: "In internal/dobbyengine/severe.go, replace the two comment lines above `Stalls []StallState` (\"Stalls are the stalls the run stands in: at most one of its stop or driver, each open question,\" / \"and those of a running child's agents, gate holds, verify and row.\") with \"Stalls are the stalls the run stands in: those of its stop and its driver, each open question,\" / \"and those of a running child's agents, gate holds, verify and row.\""
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/dobbyengine/severe_test.go:1114
    summary: Row AnEndedArbiterStallCoversNoLaterSlowStall cannot fail on what its name states, since the arbiter stall's place is stop-Code-Review-4-0 and the later idle stall's is row-Code-Review-4, so no cover could apply even if the ended arbiter stall stayed in memory.
    fix: "In TestSevereHalts_ChasePrecedence, rename the row AnEndedArbiterStallCoversNoLaterSlowStall to AnIdleStallAfterAnEndedArbiterStallIsChasedAndNeverPosted, so the name states what its assertions check: the idle stall that opens once the run runs again at the arbiter stall's row is chased and, under full, never posted. Leave its act and want values unchanged; the row stays as the decision record's criterion row for a D4 stall that ends followed by a slow stall. The ended-stall-leaves-memory behaviour at a stop stays pinned by AnUnsettledHaltCoveredByAnArbiterStallIsChasedOnAwakeTimeOnceItEnds."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/role-autonomy.md:91
    summary: The Chases section says a chased stall covers only a stall that opens there meanwhile, but coverStall covers every stall at the place not yet chased, including one that opened before the covering chase.
    fix: "In contracts/orchrole/role-autonomy.md line 91, replace \"a stall that opens there meanwhile gets no chase of its own,\" with \"any other stall there not yet chased gets no chase of its own,\" and leave the next line unchanged."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:77
    summary: The Merge danger section claims an older binary keeps and ignores the place and covered_at fields, but saveSevere replaces run.Severe with the decoded struct, so an older binary drops both fields on its next write of the run's memory.
    fix: "In _lym/landing/summary.md line 77, replace \"which an older binary keeps and ignores, so a revert undoes the change.\" with \"which an older binary drops on its next write of the run's memory; a stall it rewrote then covers nothing and is covered by nothing, so a revert undoes the change.\" Keep the Door and Blast radius lines unchanged."
---

The diff makes the change the amended entry asks for.
Each stall records its place, and a chased stall covers the unchased stalls at that place while it stands and no pause holds it.
A slow chase covers only slow stalls.
When a cover ends, `LiftedAt` resets the stall's interval.
Stop stalls now stand side by side.
The arbiter and unsettled-halt chase lines name since when and D9's way forward.
The Chases section lists every kind with its action.
The tier0 gate over `./internal/dobbyengine` passes: 1034 tests, none failing.
None of the four findings blocks.

### [LOW] SevereState.Stalls doc still says one stall per stop

**Location:** internal/dobbyengine/severe.go:159

**Issue:** The comment says the memory keeps "at most one of its stop or driver".
`readRunStall` (severe.go:453-503) now returns every stall of the stop, and `readStopStall` (stopstall.go:108-117) returns the arbiter and unsettled-halt stalls together.

### [LOW] A criterion test row cannot fail on the behaviour its name states

**Location:** internal/dobbyengine/severe_test.go:1114

**Issue:** `stallPlace` (severe.go:507-512) gives a halted stop's stall a `stop-` place and a running child's stall a `row-` place.
`coverStall` (severe.go:382-385) matches equal places only.
The ended arbiter stall and the later idle stall can therefore never share a place, and the row passes whether or not the ended stall leaves the memory.
What the row does check is that the idle stall is chased and never posted.

### [LOW] Role text narrows the cover to stalls that open meanwhile

**Location:** contracts/orchrole/role-autonomy.md:91

**Issue:** `coverStall` has no test of when the covered stall opened (severe.go:377-393).
A question asked before a verify stall opens is covered from the tick after the verify's chase.
The role text tells the orch that only a stall opening after the chase is covered.

### [LOW] Change description misstates what an older binary does with the new fields

**Location:** _lym/landing/summary.md:77

**Issue:** `saveSevere` (severe.go:772-785) sets `run.Severe = memory` from the binary's own struct.
`UpdateState` (state.go:165-174) keeps only the top-level keys `State` does not declare.
An older binary's struct has no `place` or `covered_at`, so its first write of the run's memory drops them.
The door stays two-way; only the claim is wrong.

## Rejected

- code-scope NIT: "Exports: No new symbol" vs the new `Place` and `CoveredAt` fields. These fields are the persistence that the goal's restart and cover points require, not a new exported symbol in the clause's sense.
- code-correctness LOW: a `settle: orch` halt chased ahead of an orphaned arbiter attempt.
  - D9 orders no kinds. A severe chase covers the later stalls at its key, so whichever severe stall is chased first covers the others.
  - D9's example ("a halt D4 chased gets no settle: orch chase while the D4 stall stands") presumes the D4 chase came first, and the code honours it then.
  - The halt's own way forward, "settle the halt", is a valid action at that stop.
