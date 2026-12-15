```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I map each change in the diff to the goal point or post-Discussion entry it builds.

**Decisions:** the goal points under `## Goal` and the one `Added after Discussion` entry.
- R1: `motif` is only for new building that needs planning. A bug fix or an enhancement inside existing frames runs `darn` with no motif first.
- R2: `arras` runs only after a `motif`, so every arras task builds from a stored record.
- R3: `arras` is chosen only when a part cannot be cut into at most four chained `darn` parts. The `cost_line` says why, and the checks refuse an arras part with no reason.
- R4: every part filed from a Sketch runs `light`.
- C1: the template states the rules, and the checks refuse any profile but `light`.
- C2: a discussed task with no profile resolves to `light`.
- C3: an `arras` task with no stored record is refused at release and at run start, with a way forward naming `motif`.
- C4: the board-policy motif line limits motif to new building that needs planning, never a bug fix or light enhancement.
- A1 (added after Discussion): an arras part that crosses a trust or process boundary takes `solid` and names the boundary. The checks accept `light`, or `solid` with a named boundary, on arras, and only `light` on darn.

**Per change:**
1. Raddle checks `sketchProfiles`, `arrasReasonPattern`, `boundaryPattern` and the three new check constants (`internal/raddleparser/check.go`), with the new `BoardContext` fields: traces to C1, R3, R4 and A1.
   - Forced edits: `raddleparser/doc.go`; the test rows in `check_test.go` and `fixture_test.go`; `loomcli/raddlecontext.go` filling the fields from the new `runprofile.LightProfile`/`SolidProfile` constants; the fixture updates in `loomcli/raddleverbs_test.go` and `loomshed/raddlecheck_test.go`.
2. Raddle template edits (`contracts/stencils/raddle/raddle-template-agent.md`): traces to C1, R1, R3, R4 and A1.
3. Proposal spec edits (`contracts/specs/raddle-proposal-spec.md`): the profile rule, the two cost-line phrases, the three checks, the filing skip and the example updated to `light`. Forced by change 1, since the spec documents the checks; traces to A1 and R3.
4. `runprofile.TaskProfile`, its doc and its test: traces to C2.
   - Forced call-site edits: `battencli/runsettings.go`, `accountpick.go`, `wire.go`; the `battenshed.RunSettings.Discussed` field; `beamcli/dobbytriage.go`; `orchcli/rolerequests.go`; `loomcli/sharedbootstrap.go` (`writeRunUsage`/`runUsageRecord`) and its test rows; the `runsettings_test.go` row.
   - Each of these callers resolved a profile through `Default` before, and C2 says the resolution changes. The usage-record change follows from C2 because cost cells key on the recorded profile.
5. Release refusal (`boardengine/arrasrelease.go`, `board.go` wiring, `doc.go`, `arrasrelease_test.go`): traces to C3 at release.
6. Start refusals renamed from `tapestry` to `motif` (`battencli/startguard.go`, `loomcli/sharedbootstrap.go` `noStoredRecordStartRefusal`, `loomcli/wiring.go` `recordSeedDeps`, the `loomshed/recordseed.go` doc): traces to C3 at run start.
   - Forced test edits: `startguard_test.go`, `startguard_integration_test.go`, `sharedbootstrap_test.go`, `wiring_test.go`, `smoke_prebootstrap_integration_test.go`, `smoke_recordseedresume_test.go`.
   - `startguard_integration_test.go` now releases before setting `recipe: arras`, which change 5 forces.
7. Board-policy motif bullet (`internal/heddleengine/board-policy.md`): traces to C4 and R1.
8. Board-policy line "Never set `recipe: arras` on an entry": traces to R2. It is policy wording of a goal rule, not unrequested scope.

**Per decision:**
- R1: changes 2 and 7.
- R2: changes 5, 6 and 8.
- R3: changes 1, 2 and 3.
- R4: changes 1 and 2.
- C1: changes 1 and 2.
- C2: change 4.
- C3: changes 5 and 6.
- C4: change 7.
- A1: changes 1, 2 and 3.

**Findings:** none. Every change traces to a decision or is forced by one, and every decision has at least one change that builds it. No commit in the range has a `Pattern-Departure:` trailer, and none is needed.

Tool calls: none. I made no tool calls and created no throwaway repositories.
