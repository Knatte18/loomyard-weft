```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal points in the board entry and report scope gaps.

**Decisions (decision record alone, from the board entry under `## Goal`; the record has no `Added after Discussion` entries):**
- **G1** — Decide whether the area should read its hub-wide grants from `_tenter/` in Bolt while machine-specific values stay local. The board entry's title is "Decide whether the closed area reads its hub-wide grants from Bolt".
  The Goal's other sentences are background, not separate points: the area still builds its rules from the machine-local `area-<hub key>.grants.yaml`, and the arbiter's F8 ruling left this question out of the earlier run.

**Changes:**
- **C1** — `docs/area-contract.md:66-71`: a new paragraph in "The grant list" says the list stays on each machine and never goes into `_tenter/`. It gives the reasons and points to `lym config area` on each machine for shared grants. This traces to **G1**: it answers the question "no" and records the reason where readers of the grant list look.
- **C2** — `pattern/PATTERN-config-layers.md:84`: one rule line says no part of the grant list is read from `_tenter/`. This traces to **G1**. It is also forced by C1, because the local-files rule describes where the grant list lives and has to state the same answer.

**Per decision:**
- **G1** is built by C1 and C2. A "no" answer needs no `areaengine` change, and the diff makes none. That matches the code as it stands: `internal/areaengine/grantsfile.go` `LoadGrants` is the only reader, and `internal/areacli/configarea.go:215` is the only writer.

**Findings:** none. Every change traces to G1 and G1 is built. Whether the record's `## Decisions` section should also have held the call is a question about the answer key, which the rubric's "Do not flag" list keeps out of this review.

**Tool calls:** none made. No throwaway repositories created.
