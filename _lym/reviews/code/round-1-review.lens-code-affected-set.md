```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff through the code-affected-set lens, covering everything outside the changed lines that the diff's changes force.

**Affected set, per change:**

1. **`triageNotes` gains a `vocabulary` parameter** (`internal/beamcli/dobbytriage.go:97`).
   - It has two callers: `hubTriageDeps`'s `Notes` closure (`dobbytriage.go:38`) and `TestHubIntakeDeps_ReadsTheBoard` (`dobbyintake_integration_test.go:165`). Both are updated. **Covered.**
   - `hubTriageDeps` is called at `internal/beamcli/dobbydeps.go:611` and at `dobbyintake_integration_test.go:198,208`. Its signature did not change. **Covered.**
2. **`triageItems` gains a `waits` argument** (`internal/dobbyengine/triage.go`).
   - Callers: `triageLine`, `sweepLine` and `startTriageAgent` (`triageagent.go:251`, which passes `false`). The triage agent still makes drafts and releases none, which matches `contracts/stencils/beam/beam-template-triage-agent.md:44-45`. **Covered.**
3. **`NoteView` gains `ModuleLabels` and `ModuleWaits`.**
   - The one producer is `triageNotes`. The readers are `releaseWaits` and the tests in `intake_test.go` and `dobbyintake_integration_test.go`. **Covered.**
4. **Wording of the triage, sweep and hand-on lines** (`triageLine`, `sweepLine`, and `triageHandOnLine` through both).
   - The orch-side readers are updated: `contracts/orchrole/role-triage.md` and `contracts/stencils/autonomy/autonomy-kind-triage.md`.
   - The doc readers are updated: `internal/dobbyengine/doc.go:905-918` and `docs/overview.md:1058-1063`.
   - Tests updated: `intake_test.go` (two subtests) and `triageagent_test.go:350`. No other test asserts the old `"draft offer"` wording on a triage line; the only remaining hit, `intake_test.go:701`, is the new override subtest.
   - Checked and still true: `docs/overview.md:2437-2457`, where "setting no `depends_on` and releasing none" describes the triage agent, whose behaviour is unchanged.
   - `contracts/stencils/autonomy/autonomy-kind-draft-offer.md` reads the offer's waits at offer time, board-wide, so tasks the orch released from a triage line show up as waits there.
   - **Covered.**
5. **`release-draft` row text** (`internal/stopclass/actions.go`).
   - The rendered copy in `docs/overview.md:2559` matches it word for word. No tracked AUTONOMY.md copy exists.
   - `internal/heddleengine/board-policy.md:39`, the enforcing text, says only where the row reads `operator`, so it stays consistent.
   - `internal/autonomyengine/doc.go:63-66` describes only the offer, which is unchanged.
   - `contracts/orchrole/orch-role.md:299` names the row by id only.
   - **Covered.**
6. **Board config loaded inside `Notes()`** (`fabricengine.ConfigDirs(worktree)` with `boardengine.LoadConfig`).
   - This copies the existing `moduleBoard` wiring at `internal/beamcli/dobbyautonomy.go:165-177`. Under PATTERN-cwd-resolution, the engines still get absolute paths and `beamcli` is wiring, so it fits. **Covered.**
7. **Repository rules and PATTERN entries.**
   - PATTERN-autonomy-table: Go asks `stopclass.Decide` with the note's cell reading in `orchReleases` and compares no level. The orch texts name the `release-draft` row by id and restate no cell.
   - PATTERN-autonomy-module: no prompt branches on level; the role text branches on what the line asks.
   - PATTERN-config-key-names: no new config key is named. `depends_on` is a board field.
   - PATTERN-stencil-ownership: the stencils are still read through `stencilstore`.
   - No declared PATTERN changes for this round. **Covered.**
8. **Commit messages.** The range has one commit, `2359972ed`, with no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. None is needed: this is an enhancement, and the one test-assertion change, `triageagent_test.go:350`, swaps the expected wording rather than loosening a check. **Covered.**
9. **Stencil wording against the board entry.**
   - `role-triage.md` drops "the agent's and yours" from the draft-offer sentence and adds the same-step exception for the orch's own tasks.
   - `autonomy-kind-triage.md` keeps the old rule as its "Otherwise" branch.
   - No rule the board entry left alone is dropped or weakened, and the operator-hold check is kept. **Covered.**

**Findings:** none.

Tool calls:
1. Grepped for callers of `triageNotes`, `triageItems` and `hubTriageDeps`, and for texts carrying the draft-offer wording. The manifest held only the definitions, not every caller or text.
2. Read `internal/autonomyengine/relay.go`, the `docs/overview.md` triage mentions, the `intake_test.go` wording assertion, the triage-agent stencil and `dobbyintake_integration_test.go:196-230`, to check readers of the changed wording that the manifest lacked.
3. Read `docs/overview.md:2430-2460`, the bug-hunt research mention, and the triage and `release-draft` mentions in `board-policy.md` and `autonomyengine/doc.go`, to check the triage-agent section and the doc copies of the row.
4. Read `internal/autonomyengine/doc.go:55-75` and searched for tracked copies of the `release-draft` row text, to check for a stale rendered copy.

I created no throwaway repository.
