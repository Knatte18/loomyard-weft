```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the board entry's goal points and checked that every goal point is built.

**Decisions** (the decision record alone is the answer key; it has no `Added after Discussion` entries):
- **G1:** carry the `api-error` cause through to the final `died` outcome, so the seat's death reports why.
- **G2:** class a seat death that follows `idle-stalled cause=api-error` as transient, so the step loop re-steps it.

**Per change:**
- **C1, shuttle reports the stall a run died in** → G1.
  - The `Result.DeathCause` field and the widened `Result.APIError` meaning (`internal/shuttleengine/run.go`).
  - `apiErrorStallBeforeDeath` (`internal/shuttleengine/waitshadow.go`).
  - `finalize` sets both fields on a died run that its own `Stop` did not end, and logs `deathCause` on the `run finished` line (`internal/shuttleengine/wait.go`, lines 2093–2098 and 2159).
- **C2, the `ErrAgentDiedOnAPIError` sentinel** (`internal/shuttleengine/wait.go`) → G2, with G1's naming. It is the sentinel the classifier matches.
- **C3, the seats producer wraps the cause:** `diedError`, plus the chair and writer call sites in `internal/shedadapters/multillm.go` → G1 and G2. The step's error text now names the API error, and the error carries the sentinel.
- **C4, the `TransientAgentAPIError` class** (`agent-api-error`, `internal/shedengine/transient.go`) → G2. The class is not driver-bounded, so the step loop re-steps it.
- **C5, `shedtransient.Class` maps the sentinel to the new class** (`internal/shedtransient/shedtransient.go`) → G2.
- **C6, the docs:** `internal/shuttleengine/doc.go`, the `waitshadow.go` file header, `internal/shedadapters/doc.go`, `internal/shedtransient/doc.go`, and the `mapOutcome` and `writerExit` doc comments. Each is forced by C1, C3 or C5.
- **C7, the tests:** `TestAPIErrorStallBeforeDeath`, the `multillm_test.go` rows and the `shedtransient_test.go` row. Each is forced by C1, C3 or C5.
- **C8, commits c2bcae435 and 70ba9d731:** they only rewrite the line breaks of C1–C6's comments, so they are forced by those changes.

**Per decision:**
- G1 is built by C1 and C3, with C2 supplying the name.
- G2 is built by C2, C3, C4 and C5.

**Findings:** none. Every change traces to G1 or G2, or is forced by a change that does. Both goal points are built.

- The session-state line still logs `dead cause=other`. The goal's ask names the final `died` outcome, which `Result` and the producer's error now carry, so I did not raise it.
- Out of my lens, for the handler: the bouncer judge and the burler producers still wrap a bare `ErrAgentDied`. The goal names only a seat death, so this is no scope gap.

Tool calls: none. My context already held everything the procedure needed. I created no throwaway repositories.
