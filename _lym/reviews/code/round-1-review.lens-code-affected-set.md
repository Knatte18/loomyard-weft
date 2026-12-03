```yaml
lens: code-affected-set
outcome: reported
```

Task: own the code-affected-set lens. Per change, what reads, calls or describes it, and whether the diff keeps it right.

**List: per change, the set found, covered or not**

- **New kind block in `internal/hubevents/event.go`**
  - Set: the shared block in `loomyard/.scratch/hub-event-kinds.md` that hub-event-digest uses.
  - Covered: it matches byte for byte and sits directly after `KindReplayRefused`.
- **`boardengine.RecordEvents`**
  - Set: callers in configcli, hubreconcile, beamcli, loomcli, battencli, tendercli and creelcli, and the `Append` section of `pattern/PATTERN-hub-events.md`.
  - Covered: the background already says `Append` takes a five-second bounded wait.
- **`hubevents.ConfigChangeDrafts` and the D9 rule that every program rewriting config records its own events**
  - Set: configcli set, unset and edit on every layer (covered); the hubreconcile walk, carries and renames (covered).
  - Also: `hubevents/doc.go` ("every program that rewrites config records its change") and the PATTERN background bullet.
  - Not covered: the config writers outside those sites (finding 1).
- **Program actors**
  - Set: `beamcli/dobbybolt.go:35` `dobbyActor`, which uses `agentname.FormatScopedProgram`, and `hubreconcile/events.go` `eventActor = "hubreconcile"`, against PATTERN-hub-events ("names itself as the actor") and PATTERN-agent-addressing.
  - Partly covered (finding 2).
- **The `--why` flags (loom, batten, tender, config) and `noticeOutcome`**
  - Set: `role-autonomy.md` "A why on every call", the PATTERN background "A why on every call", and the doc.go files of loomcli, battencli, tendercli and configcli.
  - Covered: every verb the role text lists has the flag, and `decision add` keeps `--rationale`.
- **Task-making wording (D7, D12)**
  - Set: `role-autonomy.md:48` (severe class 2), `heddleengine/board-policy.md:30`, `glossary.md:11`. A search of `contracts/` and `internal/**.md` found no other "only the operator makes, promotes or releases" text.
  - Covered: `plugins/ly/skills/board-policy` does not exist in this tree, and the record's Takes line allows the heddle shipped layer instead.
- **Import-seam tests**
  - Set: `dobbyengine` and `hubreconcile` allowed lists (updated in the diff); seam tests in `creelengine`, `sheddriver`, `loomcli` and `battencli`.
  - Mechanical gate's subject; not judged.
- **`sheddriver.Deps.RecordSettlement` and `SettlementText`**
  - Set: the loom and batten driver wirings (both filled), the stopidentity test fixture, and `sheddriver/doc.go`.
  - Covered.
- **`creelengine.Options.RecordEvent`**
  - Set: `creelcli` `serveDaemon` (filled) and `creelengine/doc.go`.
  - Covered for wiring. Readers of the slug format belong to other lenses.
- **`RunState.HaltEvent` JSON key**
  - Set: dobby state readers.
  - Covered: `omitempty`, and records tolerate unknown keys.
- **Changed test expectations (configcli, hubreconcile)**
  - Set: `Loosened-Check` trailers on 53fa6a129.
  - Covered: one trailer per widened assertion, each with an observed cause.
- **Declared PATTERN changes**
  - The directive declares none, so there is nothing to check landed.

**Findings**

1. **MEDIUM · design · `internal/hubevents/doc.go`, the `ConfigChangeDrafts` paragraph (also `pattern/PATTERN-hub-events.md`, config-change bullet)**
   - Summary: D9 asks every other program that rewrites config to record one event per changed key at its call site, and the new doc claims that. Several config writers the diff does not touch still rewrite layer files with no event:
     - `internal/hardencli/cli.go:293`: `configengine.Set` on loom, worktree layer.
     - `internal/gatecli/pair.go:380`: `configengine.Set` on gate, machine layer.
     - `internal/shuttleengine/claudeengine/accountmigrate.go:77`: `configengine.Unset`, machine layer.
     - `internal/loomcli/pawlwiring.go:232`: `configengine.Unset` on beam, worktree layer.
     - `lym config reconcile --apply`: `internal/configcli/configcli.go:753`, which records nothing.
   - The enumeration gap is filed once, as a method gap.
   - Fix: record `ConfigChangeDrafts` at each of these call sites, snapshotting the file before the write. Otherwise, narrow the doc's claim and have the parent rule on the gap.

2. **LOW · consistency · `internal/hubreconcile/events.go:20` (`eventActor = "hubreconcile"`)**
   - Summary: the dobby names itself through `agentname.FormatScopedProgram` (`internal/beamcli/dobbybolt.go:40`), giving the `<shortname>:PROGRAM` form lym's programs use. hubreconcile names itself with a bare literal, so the record's program actors come in two shapes.
   - PATTERN-agent-addressing says names go only through `internal/agentname`.
   - Fix: render hubreconcile's actor in the same program form through `agentname`, or have the parent accept the bare form for programs that have no strand.

3. **LOW · design · `internal/beamcli/dobbybolt.go:37-43`, as used by `dobbyEventRecorder` (`internal/beamcli/dobbyevents.go:289-293`)**
   - Summary: when the shortname does not read, `dobbyActor` returns "", and the recorder then appends the dobby's events with an empty actor. PATTERN-hub-events says a program "names itself as the actor".
   - Fix: fall back to a named actor when the shortname does not read, or skip filling and log.

Tool calls:
1. Listed the import-seam test files of the touched packages, because the manifest lacked their allowed-import lists.
2. Searched contracts and internal markdown for other task-making wording, and read the PATTERN.md line and the full `pattern/PATTERN-hub-events.md`, because the manifest named the background but had not read it.
3. Read `loomyard/.scratch/hub-event-kinds.md` and `dobbyActor`, to compare the shared block and the actor naming; neither was in context.
4. Searched the other config writers' call sites and the `config reconcile` verb, because the manifest had only the file list, not the calls.

No throwaway repositories were created.
