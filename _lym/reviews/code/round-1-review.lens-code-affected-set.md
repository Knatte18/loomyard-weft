```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I traced what the diff's changes force outside its own lines.

**Set per change**

1. **`end_pull_request` board field**
   - Covered: upsert keys, action-entry refusal, normalize, replay table, event keys, approval guard and replayed approval, scope compare, `lym board goal`, upsert help, goal spec, overview, `PATTERN-config-layers`.
2. **`LookupPullRequest` answers `review` for a marked beam**
   - Covered: `internal/beamcli/deps.go:462` (ready, land, pr close, reviewWait) and `internal/loomcli/landingdeps.go:670`.
   - Not covered: the board's Settings table and mode line (F1), and the lookup's package doc (F4).
3. **Auto written without a hand edit** (`writeNewBeamSettings`, `start-goal`, the dobby's `TurnAutoOff`)
   - Covered: goal spec, role-beams, beamcli and pawlengine docs, the overview's beam and dobby bullets.
   - Not covered: the overview's Autonomy section and its Beam-Up text (F2), the orch role's level rule and the `set-autonomy` row (F3), the dobbyengine package doc (F4).
4. **`createDeps.Verb` and `SelfDriven`, refusal texts**
   - Covered: the hub wiring and the test world. Texts elsewhere that name `lym beam create` (`beamfork.go:76`, `startguard.go:484`, `cancelcmd.go:77`, `adopt.go:258`) stay true.
5. **`OwnerRequest.SelfDriven`**
   - Covered: `planOwnerWrite`, `settleOwnerWrite` and its test. Other `SetOwners` callers leave it false.
   - Not covered: the neighbouring field's doc (F5).
6. **`TaskView.GoalStands`, `State.GoalWork`, `Deps.TurnAutoOff`**
   - Covered: `DobbyTasks`, its test, `hubDobbyDepsStarting`. The state key is additive.
7. **Budget notice and note text**
   - Covered: `TestStartReady_ReachedBudget`. No other reader found.
8. **New verb `start-goal`**
   - Covered: command registration, group help, package doc, glossary, overview, integration refusal table.
9. **Declared PATTERN changes**: the directive declares none, and the one pattern edit matches the code.
10. **Commit messages**: no `Pattern-Departure:` or `Loosened-Check:` trailer, and I found no loosened assertion in the diff's test hunks.

**Findings**

**F1. MEDIUM, design. `internal/hubgeom/beammodes.go:187`**
- Summary: the board shows the wrong `beam.pull_request` for a beam marked `end_pull_request`.
- Evidence: `readBeamSettings` reads the key through `readBeamSetting` and `dobbyengine.LookupWithSource` (`beammodes.go:223`), which never looks at `EndPullRequest`. Only `LookupPullRequest` does (`internal/dobbyengine/tasksetting.go:97`).
- Effect: a new goal beam has `off` in its `beam.yaml` (`internal/loomcli/pawlwiring.go:302`), so the Settings table and mode line show `off`, set by the beam itself, while its landing reads `review`. The `BeamModes` doc says "Each per-task setting is read as the runs read it."
- Fix: have the board's pull request cell show how the beam's own landing goes when the mark is set. Extend the existing `internal/hubgeom/beammodes_integration_test.go` if a case is wanted.

**F2. MEDIUM, consistency. `docs/overview.md`, section Autonomy (about lines 2945-2955) and the beam bullet (1244-1247)**
- Summary: the overview still states rules this diff ends.
- Evidence: it says "Only the operator sets the level or an override, by hand" and "lym never changes it on its own". It also says of a beam with no level of its own that "a new beam starts that way". The beam bullet says Beam-Up removes the forked `beam.autonomy` "so the beam inherits them".
- Now Beam-Up writes `on` (`internal/loomcli/pawlwiring.go:307`), `start-goal` writes `on` (`internal/beamcli/startgoal.go:191`), and the dobby writes `off` (`internal/dobbyengine/goalautonomy.go:66`). The diff edits other parts of the same file (683, 1211, 1361) and leaves these.
- Fix: name the approved-goal exception in both places.

**F3. MEDIUM, consistency. `contracts/orchrole/orch-role.md:90` and the `set-autonomy` row in `internal/stopclass/actions.go:234`**
- Summary: the orch gets two rules that contradict each other on turning auto on.
- Evidence: the role says "Only the operator sets or unsets the level: never set or unset `beam.autonomy` or `beam.autonomy_cells` yourself." The row reads operator at both levels. The new text at `contracts/orchrole/role-beams.md:31-36` tells the orch to run `lym beam start-goal`, which sets that key for the beam.
- The `feature-note` row already carries its approved-goal exception in its own text, and `set-autonomy` has none. An orch that follows its always-loaded role can refuse the step or ask the operator again.
- Fix: state the one exception, `lym beam start-goal` under an approved goal, in the role line and the row text. Render the overview table again, since `TestOverviewAutonomyTable_MatchesTheRenderer` compares the two.

**F4. LOW, consistency. `internal/dobbyengine/doc.go:444-455`**
- Summary: the package doc is stale on the lookup and silent on the new dobby step.
- Evidence: it says the first place that sets the key decides and "A beam's place reads its worktree's own files", with no word of the `EndPullRequest` mark that now wins. My grep of the file for budget and limit shows no mention of turning auto off for the dobby's own beam, though the doc lists the dobby's other steps. `pattern/PATTERN-config-layers.md` points to this doc for "what each place reads".
- Fix: add the mark to the lookup text, and one bullet for the auto-off step.

**F5. NIT, consistency. `internal/boardengine/ownerset.go:102-105`**
- Summary: the doc of `OwnerRequest.RootDriven` is no longer true beside the new field.
- Evidence: it says "Without Takeover, a root-driven beam the request names keeps no owner." With `SelfDriven` and no `Takeover`, `planOwnerWrite` now records the owner (`internal/boardengine/ownerplan.go:100-103`).
- Fix: say "Without Takeover or SelfDriven".

**Tool calls**
1. Grep for the budget field and goal-approval texts: the context lacked the full list of places that enumerate goal fields.
2. Grep and read of `beammodes.go` and `pr.go`: the context lacked who shows the pull request setting.
3. Grep for the root-driven mark and `beam.autonomy` in docs, contracts and packages: the context lacked the prose that describes them.
4. Read of `orch-role.md`, `role-beams.md` and dobbyengine `doc.go` spans, with a grep for verb names: the context held only grep hits of these.
5. Read of the overview's beam and autonomy sections, the board's setting labels and the settlement rows: one hop beyond the hits of call 3.
6. Read of the goal spec's opening, with greps of the dobby state keys, the package doc and the skills: to check for further readers.

I created no throwaway repository.
