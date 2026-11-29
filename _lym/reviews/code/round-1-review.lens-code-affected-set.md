```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff through the code-affected-set lens.

**Per change, the set found and whether it is covered:**

1. **`Runs` seam in `hubDobbyDepsStarting` now reads each listed run's autonomy and can post a refusal** (`internal/beamcli/dobbydeps.go:432-438`).
   - Engine callers of `Deps.Runs`: `drivePasses` (`internal/dobbyengine/passes.go:203`), which runs only when `tick` is scheduling (`loop.go`, the `scheduling` gate before `drivePasses`), and `heartbeat` with nil runs (`passes.go:318`), called at `Run` start (`loop.go:308`) and every `heartbeatInterval` (`loop.go:630`) whatever the scheduling gate says.
     The new behaviour is reachable from both. Code covered; the description is not (finding F1).
   - Seam contract doc `Deps.Runs` (`internal/dobbyengine/loop.go:101-103`) promises no absence of side effects, so it is not left wrong. Covered.
   - Other tests that call `Runs()` over a seeded run (`dobbydeps_integration_test.go:326-332`, and the push-summary test at 170-200) have no `beam.yaml`, so the read succeeds and nothing posts. Their assertions are unaffected. Covered.
   - Rule docs: `PATTERN-config-layers` says a per-task beam setting is read only through dobbyengine's lookup over `TaskSettingChain`. `AutonomyWithRefusal` does exactly that (`internal/hubgeom/autonomy.go:40-68`). Covered.
   - Other repository docs on when a refused `beam.autonomy` is told: none in `contracts/orchrole/*`, `docs/overview.md`, `contracts/specs/*`, `PATTERN.md` or `pattern/*` (greps found none). `hubgeom/doc.go:64` stays true. Covered.
2. **`runAutonomyStamps.level` split from `stamp`**, with the type doc extended (`dobbydeps.go:139-164`). Callers are the three `stamp` closures (`dobbydeps.go:395, 489, 505`) and the `Runs` seam. They are unchanged in behaviour. Covered.
3. **`beamcli` package doc** (`internal/beamcli/doc.go:215-219`) states the listing read. It is consistent with the code, since both listing paths are dobby ticks or heartbeats. Covered.
4. **Test refactor** into file-level `refusalPrefix`, `postedMail`, `orchMailHub`, `writeAutonomy` and `postedMails`. The stamp test keeps every assertion: the same rows, the same `want` sequence, and the superseded check now inside `postedMails`. Tier 1 is used, and the lack of `t.Parallel` is justified by the process-global env var, per `PATTERN-test-speed`. Covered.
5. **Commit messages:** `4887a679e` carries a `Root-Cause:` trailer naming the defect the diff removes. There is no `Pattern-Departure:` and no `Loosened-Check:` trailer, and none is needed. The directive declares no PATTERN changes, so none needs to land. Covered.

**Findings:**

- **F1**
  - Severity: LOW
  - Class: consistency
  - Location: `_lym/landing/summary.md:10`
  - Summary: The change description says "The dobby's scheduling step calls that seam on every tick". In the code, `tick` calls `drivePasses` only while scheduling, which is not under an adopt hold, a standing catch-up or an anchor change. The listing (and so the refusal check) also runs from `heartbeat` at start and every heartbeat interval, outside that gate. The claim overstates the tick path and leaves out the heartbeat path.
  - Evidence: `internal/dobbyengine/loop.go` `tick` (`scheduling := moving == "" &amp;&amp; !d.adoptHolds &amp;&amp; !catchingUp`, then `d.drivePasses` only under it); `internal/dobbyengine/passes.go:315-323` (`heartbeat` calls `d.deps.Runs()`); `loop.go:308` and `loop.go:630`.
  - Fix: replace that sentence with "The dobby calls that seam whenever it lists its runs: on each tick that schedules and on each heartbeat."

**Tool calls:**
1. A grep of the repo's md, yaml and tmpl files, `PATTERN.md`/`pattern/`, stencils, contracts and docs for autonomy-refusal wording. My context held only the `internal` grep, so docs outside it were unchecked.
2. `dobbydeps_integration_test.go:170-200,300-370`, to see whether existing tests that call `Runs()` assert on creel posts. My context had only their line numbers.
3. A grep of `role-autonomy.md`, `orch-role.md`, `docs/overview.md` and `shed-recipe-spec.md` for refusal wording, since call 1 listed them as autonomy docs without showing their lines.
