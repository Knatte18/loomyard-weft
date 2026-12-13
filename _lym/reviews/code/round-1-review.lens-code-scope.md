```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to a goal point of the decision record and each goal point back to the changes that build it.

**Goal points** (from the record's `## Goal`, Idea section; the record has no `Added after Discussion` entries):
- **G1:** a line's group of one becomes its own task at once, like a bundle, with profile `light`.
- **G2:** `beam.triage_wait_h` keeps only its sweep role: a note no line took, or one whose `triage_skip` was cleared, comes back after it.
- **G3:** the triage role text, the triage agent stencil and the agent's write rules in `internal/dobbyengine` follow.
- **G4:** their docs and the README follow.

**Per change:**
- **C1** `contracts/orchrole/role-triage.md:26-27, 39-41`: the grouping rule makes every group a task, and a group of one is promoted. Traces to G1 and G3.
- **C2** `contracts/stencils/beam/beam-template-triage-agent.md:39-40`: the agent's step 3 makes every group a task. Traces to G1 and G3.
- **C3** `internal/dobbyengine/triageagent.go:72-77`: the create-write wording is split into an `upsert` of a group of one, profile `light`, and a `merge` of a bundle, profile `solid`. Traces to G1 and G3.
- **C4** `internal/dobbyengine/config.go:115-116, 154-155`, `internal/dobbyengine/template.yaml:29` and `docs/overview.md:2371-2372`: `beam.triage_wait_h` is reworded as the age after which a note still a note comes back. Traces to G2 and G4.
- **C5** `internal/dobbyengine/doc.go:910-911`, `docs/overview.md:2421` and `README.md:81`: the docs now say each group becomes one task, a lone note with profile `light`. Traces to G4, forced by C1 to C3.
- No change lacks a goal point to trace to.

**Per goal point:**
- G1: C1, C2, C3.
- G2: C4, built only in part (see finding 1).
- G3: C1, C2, C3.
- G4: C4, C5.

**Findings**

1. **LOW, class `scope`.** Location: `internal/dobbyengine/config.go:115-116`, with the same wording in `internal/dobbyengine/template.yaml:29` and `docs/overview.md:2371`.
   - G2 says `beam.triage_wait_h` keeps only its sweep role. The diff keeps a second role and documents it: past the wait, a triage line lists a note still a note as due (`config.go:116`: "a triage line lists it as due, and a sweep line takes it").
   - `internal/dobbyengine/triage.go:424-426` and `:429` still mark notes due and send a probe-tick line for them.
   - The only reason given is the writer's own claim in `_lym/landing/summary.md` under "Design decisions": below `full` no sweep runs, so the due line is what brings back a note whose `triage_skip` was cleared. No ruling or `Added after Discussion` entry records it.
   - The kept role fits G2's stated purpose, bringing a note back, but not its wording "only its sweep role".
   - Fix: the parent rules on whether the due line stays as the below-`full` return path. If it does, no code changes; if not, the due mark is dropped from the code and the docs.

2. **No other scope gap or unrequested change.** C5's `README.md` and `docs/overview.md` lines are forced by C1 to C3 and requested by G4. The commit `60d3f572` carries no `Pattern-Departure:` trailer, and none is needed.

Tool calls: none; the inherited context held the diff, the record, the summary and `triage.go`. Throwaway repositories created: none.
