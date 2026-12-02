---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/loop.go:166
    summary: The Deps.HubSlots seam doc and the hubCapHeld and hubRead field docs still name the start step alone, though resumeParkedRuns now reads HubSlots and shares both fields.
    fix: "In internal/dobbyengine/loop.go, change the HubSlots seam doc's second line from \"It is read only when a start is about to go ahead\" to \"It is read only when a start or a parked run's resume is about to go ahead\". Change the hubCapHeld field doc to \"hubCapHeld reports whether beam.hub_max_runs held the last start or parked run's resume the dobby tried.\" Change the hubRead field doc to \"hubRead is the failure episode of the read of the hub's runs in flight, shared by the start step and the resume of parked runs.\""
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/doc.go:99
    summary: The package doc still says a dobby reads the hub once per tick, but the resume of parked runs and the start step each read Deps.HubSlots into their own variable, so a tick can read it twice.
    fix: "In internal/dobbyengine/doc.go, replace the line \"A dobby reads the hub once per tick and may start up to the slots that read left free.\" with \"A dobby reads the hub at most once in its resume of parked runs and once in its start step, and starts or resumes up to the slots each read left free.\""
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/dobbyengine/parked_test.go:261
    summary: "The new subtest for the hub cap has the same shape as the existing subtest \"with more parked runs ready than free slots only as many as are free resume\", so one table-driven subtest with a row per cap could hold both."
    fix: "In internal/dobbyengine/parked_test.go, merge the subtest \"a resume takes a slot under beam.hub_max_runs and waits once the hub is full\" and the subtest \"with more parked runs ready than free slots only as many as are free resume\" into one subtest \"with more parked runs ready than free slots under either cap only as many as are free resume\". Give it a table with a row setting h.fake.maxRuns = 2 over runs a, b and c, wanting [a b], and a row setting h.d.deps.HubSlots to return HubSlots{MaxRuns: 2, OtherRuns: 1} over runs a and b, wanting [a]. Each row builds its own harness with withParkSeams and park.hold = true, as the two subtests do now. Unverified: that the merged rows still fail once the hub check or the max_runs break in resumeParkedRuns is removed."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The blast radius names the dobby alone, but the diff also changes what `lym tender resume` acts on and the way forward of `lym loom goto`, which reach any run of the hub."
    fix: "In _lym/landing/summary.md, under ## Merge danger, change the line \"**Blast radius:** dobby\" to \"**Blast radius:** hub\"."
  - id: F5
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/starts.go:360
    summary: The hubCapHolds doc says it holds a start, but resumeParkedRuns now calls it for a parked run's resume as well.
    fix: "In internal/dobbyengine/starts.go, change the hubCapHolds doc's first line to \"hubCapHolds reports whether beam.hub_max_runs holds a start or a parked run's resume:\". Leave the log lines as they are, since starts_test.go asserts them."
---

The diff makes each change the board entry asks for.
A decode failure of the plan-ahead record gets its own way forward, naming the path, its removal and commit, and a goto to Ahead-Check.
A parked run holds no slot under `beam.hub_max_runs` by the rule `beam.max_runs` uses, and a resume takes a slot under both caps.
`lym tender resume` lifts the pause of a parked run and leaves it parked.
Each `Root-Cause:` trailer names the code its commit changes.
No assertion at the review base was loosened: the corrupt-record row's old way-forward text was replaced because the behaviour it pinned changed.

### [LOW] Hub seam and field docs name the start step alone

**Location:** `internal/dobbyengine/loop.go:166`

**Issue:** `Deps.HubSlots` says it "is read only when a start is about to go ahead", and the `hubCapHeld` and `hubRead` docs (`loop.go:385-388`) name the start step.
`resumeParkedRuns` (`parked.go:152-164`) now reads the seam and shares both fields.

### [LOW] Package doc says the hub is read once per tick

**Location:** `internal/dobbyengine/doc.go:99`

**Issue:** `resumeParkedRuns` reads `Deps.HubSlots` into its own `hub` (`parked.go:129,153-160`), and the start step reads it again into another (`starts.go:159,195-203`), so a tick can read the hub twice.

### [LOW] New hub-cap resume subtest could share a table with the max_runs one

**Location:** `internal/dobbyengine/parked_test.go:261`

**Issue:** The new subtest and the existing subtest at `parked_test.go:275-287` use the same harness and seams, set one cap each and assert `park.resumed`.
One table-driven subtest holds both.

### [LOW] Blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md`

**Issue:** Besides the dobby, the diff changes which runs `lym tender resume` acts on (`internal/tendercli/runintents.go`) and the refusal of `lym loom goto` (`internal/loomcli/gotoresume.go`).
Neither runs through the dobby.
The `two-way` door holds: no record or config format changes.

### [NIT] hubCapHolds doc names a start alone

**Location:** `internal/dobbyengine/starts.go:360`

**Issue:** `resumeParkedRuns` calls `hubCapHolds` at `parked.go:162`, so it now holds a resume too.
Its log lines read "hold starts" for a held resume.
`starts_test.go:106,174` assert that wording, so only the doc is worth changing.

## Rejected

- Lens code-affected-set F2's point that a held resume logs "hold starts": the log wording is pinned by existing tests and only an operator reads it, so it is kept only as the doc-comment NIT F5.
