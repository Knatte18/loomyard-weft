```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the decision that asks for it and checked that every decision has a change that builds it.

**Decisions** (amended board entry, `_lym/discussion/decision-record.md`):
- **G1**: before the area's process restricts itself, close or mark close-on-exec every descriptor it does not mean to pass in (Goal, "Open descriptors keep their rights").
- **G2**: state that rule in the design.
- **G3**: a test opens a writable file outside the allow list before the area starts, and checks that no process in the area can write through it.
- **G4**: set `GOTELEMETRY=off` in the area's environment. The added entry A1 replaces this.
- **A1** (Added after Discussion, parent): set nothing for Go telemetry, and record the trial 4 finding in the trials report ("trial 4 and its preamble"). The descriptor half stands.

**Change → decision:**
- **C1**, `internal/areaengine/restrict_linux.go` (`closeInheritedDescriptors`, called first in `Restrict`): builds **G1**.
- **C2**, the `internal/areaengine/doc.go` paragraph, the `Restrict` doc comment and the `docs/overview.md` area entry: builds **G2**.
- **C3**, `internal/areacli/area_test.go` (`StartBootsAServerInsideTheDomain` hands `lym area start` a writable descriptor at fd 5, then checks that no process inside the area holds `carried` open): builds **G3**.
- **C4**, `internal/areaengine/restrict_linux_test.go` plus the `childEnv`/`childBodies` hook in `testmain_test.go`: forced by C1. It is the tier-1 test of the changed `Restrict`, and the hook is the child-body mechanism PATTERN-test-speed prescribes.
- **C5**, the `docs/research/platform/landlock-trials-2026-12.md` preamble `outcome` and the `docs/research/README.md` index entry:
  - the trial 4 half builds **A1**;
  - the trial 7 half is forced by C1, since PATTERN-research-preamble requires a change that acts on a study to update its preamble and index entry in the same change.

**Decision → changes:**
- **G1**: C1, with C4 as its test.
- **G2**: C2.
- **G3**: C3.
- **G4**: no change, as A1 asks. The diff adds no `GOTELEMETRY` setting anywhere; the only telemetry-mode write in the tests is the existing one in `cli_test.go:60-61`.
- **A1**: C5.
  - A1's "trial 4 and its preamble" could be read as also asking for an edit in trial 4's body, which the diff leaves alone.
  - PATTERN-research-preamble says a change acting on a study "leaves the rest of the report as it was" (`pattern/PATTERN-research-preamble.md`). Where a constraint and the answer key differ, the constraint wins, so that reading would be no defect either.
  - Recording it in the preamble and the index entry satisfies A1 as the constraint allows. No finding.

**Findings:** none.

Every change traces to a decision or is forced by a traced change, and every decision is built (G4 by its dropping, as A1 asks). No `Pattern-Departure:` trailer is present, and none is needed.

Tool calls: none; my context already held everything this lens needed. Throwaway repositories created: none.
