```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, I traced what the change forces outside the lines the diff touches and checked whether the diff left any of it wrong.

**Per change: what it affects, and whether that is covered**

- **New `stopclass` piecer action rows** (`internal/stopclass/actions.go`):
  - `actionOrder`: covered.
  - `TestDecide_ActionRows`: covered.
  - The overview's autonomy block, `docs/overview.md:2243-2248`: covered. `TestOverviewAutonomyTable_MatchesTheRenderer` holds it.
  - The rendered `{{.autonomy_table}}` in `role-autonomy.md`: covered. It is rendered from the table.
  - The setting-key map in `orchengine/autonomytable.go`: no new setting verdict, so nothing to add. Covered.
- **New keys `beam.piecer` and `beam.piecer_timeout_min`** (`beamsetting`, `dobbyengine` Config, `ConfigSpec`, `template.yaml`, `LoadConfig` bound, `config_test` defaults):
  - The keys are covered in each of those places.
  - `landingshed/finalize.go`'s `unnamedBeamKeys` is **not covered**: these worktree-wide keys are missing from it (finding 1).
  - Every Go message that names a key goes through `keyName`: covered.
- **New role `piecer`**:
  - `agentconfig` `roles` and `template.yaml` skills: covered.
  - `agentname.RolePiecer`: already there at the base.
  - `hubevents/importance.go:27` lists `agentname.RolePiecer` as an important actor: covered.
  - Stencil registry and `roleOpeningStencils`: covered.
  - The `shuttleparity` producer: covered.
  - `seam_enforcement_test` allows the `agentname` import: covered.
- **New stencil `beam-template-piecer`**:
  - Renders both the parent directive and the edit directive: covered (PATTERN-stencil-ownership).
  - Asks the agent to load no skill: covered.
  - Every marker is filled by `PiecerPrompt` and by the parity builder: covered.
- **New `Geometry.PiecerDir`**:
  - `hubgeom.DobbyGeometry` sets it.
  - The test wiring sets it.
  - Covered.
- **New `State.Piecers` field**: optional (`omitempty`), and written through `UpdateState`. Covered (PATTERN-tolerant-records).
- **Behaviour change: a run notice or chase goes to a piecer at `full`**:
  - `dobbyengine/doc.go`: covered.
  - The `runnotice.go` file header: covered.
  - The `chaseStall` doc: covered.
  - `docs/overview.md`: covered.
  - `role-autonomy.md`'s seating table and Chases paragraph: **partly**. The Chases paragraph wrongly includes the batten-row halt (finding 2).
- **New `[dobby piecer]` line to the orch**:
  - `role-autonomy.md:47-49` describes it.
  - `orch-role.md:95-113`, which lists the dobby line prefixes and where each is handled, does not name it (finding 3).
- **Describer wiring moved from `dobbydeps.go` to `dobbyagents.go`**:
  - The file-length ratchet was lowered to 1497, which matches `wc -l`: covered (PATTERN-file-length).
  - Imports pruned: covered.
- **Commit messages**: no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed. Nothing to flag.
- **Declared PATTERN changes**: the directive declares none. Nothing to flag.
- **Stencil wording**: `role-autonomy.md` only adds text and drops no existing rule. Covered, apart from finding 2.

**Findings**

1. **LOW · consistency** · `internal/landingshed/finalize.go:962`
   - `unnamedBeamKeys` lists the worktree-wide beam keys that no run's `run_settings` holds: `beam.orch_wake_batched` and `beam.report_batch_min`.
   - It does not list the new worktree-wide `beam.piecer` and `beam.piecer_timeout_min`. A task's change to either is therefore named in Finalize's config-change notice as a change for the parent.
   - Evidence:
     - `internal/landingshed/finalize.go:936` (the doc comment) and `:962` (the list).
     - The new keys' own doc in `internal/beamsetting/beamsetting.go` (diff piece 008, line 9) says "which a worktree's beam.yaml sets and no run's run_settings does".
2. **LOW · consistency** · `contracts/orchrole/role-autonomy.md:150` (the added line "At `full` the chase of each stall in this list but a halt handed to you and an agent's question goes to a piecer first")
   - The Chases list includes "a halt at one of a run's own batten rows", settled from the prime (`role-autonomy.md:139-140`).
   - `piecerTakesStall` keeps a batten run's own stop with the orch (`internal/dobbyengine/piecer.go`, diff piece 009 lines 415-419).
   - The new line therefore tells the orch that this stall goes to a piecer first, which the code does not do. `docs/overview.md:2191` states the batten exclusion correctly.
3. **NIT · consistency** · `contracts/orchrole/orch-role.md:95-113`
   - The orch's main role lists each dobby line prefix (`[dobby notice]`, `[dobby chase]`) and where it is handled.
   - The new `[dobby piecer]` line, which reaches the orch at once whenever `lym-settle` is not batched, is described only in the on-demand `role-autonomy.md:47-49`.
   - `[dobby report]` is not in that list either, so this follows an existing gap rather than opening a new one.

**Tool calls**

1. Grepped for readers of `report_batch_min` and `orch_wake_batched` in docs and code, to find the key lists the new sibling keys should join. The manifest held none outside `dobbyengine`.
2. Read `role-autonomy.md:120-150` and grepped for `RoleTackler` and `tackler` registrations and tests. This gave the full Chases list the new line qualifies, and the sibling role's touchpoints.
3. Read `finalize.go:925-960` and grepped for the beam key constants. This gave the doc and code of the never-named key list.
4. Read `finalize.go:960-966`. This gave the full `unnamedBeamKeys` list, which the previous grep line had truncated.
5. Grepped the orch role files for the dobby line prefixes. The manifest did not hold `orch-role.md`'s line-prefix list.

I created no throwaway repositories.
