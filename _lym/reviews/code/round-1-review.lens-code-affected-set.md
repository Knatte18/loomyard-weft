```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I found what calls, reads, documents or asserts it, and checked whether the diff keeps that consistent.

**Affected set per change**

- `addedStepsWarnings` signature (`recipeOf` became `warningOf`): its callers are `siblings.go:131` `report` and `raddlefile.go:225` `filedStepsWarning`. Both are updated. No test calls it directly. Covered.
- New `Board.stepsWarning`, which joins two warning kinds:
  - `WriteReport.StepsWarning` doc in `siblings.go` is updated.
  - Consumers in `boardcli/cli.go` (289, 783, 791, 868, 1271) and `boardserve/write.go` (139, 194) join it as an opaque string. Covered.
  - `FileRaddle` doc at `raddlefile.go:113` and `filedStepsWarning` doc at `raddlefile.go:217` still say one line per task, for steps only. Not covered.
  - The parent notice loop in `loomcli/raddlewiring.go:250-258` splits on newlines, so it copes.
- New seam `Config.GateCallRefused` and its `boardengine.New` callers:
  - `boardcli/cli.go:191` sets it, and `serveOptions` inherits it.
  - `boardengine.OpenHub` (`config.go:311`) does not set it. `loomcli/raddlewiring.go:102` `openHubBoard` uses `OpenHub` for raddle filing, so that path stays silent.
  - `retrocli/cli.go:254` `openBoard`, `beamcli`, `ideengine`, `battencli`, `runpusher` and `loomcli/pusher.go` do not set it. These are status or other writes, not task-filing writes.
  - Not covered for the raddle split.
- Behaviour "a board write warns of a refused gate call":
  - The package doc `boardengine/doc.go:563-577` (`# Steps outside a run`) describes only the steps warning. Not updated.
  - The board skill `plugins/ly/skills/board/SKILL.md:148-155` lists what adds a `warning` key and does not mention the gate call. Not updated.
  - `boardcli/doc.go` is updated. Covered.
- New `gatecli.RefusesRunAgentCall`: `gatecli/doc.go:204` is updated, its only callers are `boardcli/gatecall.go` and the tests, and `tmuxTierRefusal` is unchanged. Covered.
- `boardcli/cli.go` file length: 1527 lines, equal to its ratchet entry at `cmd/lym/filelength_test.go:32`. Covered.
- Commit messages and departures: one commit, with no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed. The directive declares no PATTERN change. Nothing to check.
- Stencils under `contracts/stencils` and `contracts/orchrole`: none describes what a board write warns about. Nothing affected.

**Findings**

1. **BLOCKING · design.** The raddle split files tasks with no gate-call judgement.
   - Location: `internal/loomcli/raddlewiring.go:102`, which opens the board through `boardengine.OpenHub` at `internal/boardengine/config.go:311`.
   - `OpenHub` → `HubConfig` → `New(cfg)` leaves `GateCallRefused` nil.
   - So `FileRaddle` → `filedStepsWarning` → `stepsWarning` → `refusedGateCallsWarning(task, nil)` returns "" for every filed task.
   - The change description says the warning applies to "the tasks a split files". The diff does not bear that out.
   - The split is the main path by which a Sketch's tasks get their scope, so entry scoping stays unchecked there.
   - Evidence: `config.go:311-317`, `raddlewiring.go:102-108` and `raddlewiring.go:240-258`, `_lym/landing/summary.md:12`.
2. **MEDIUM · consistency.** The package doc was not updated for the new warning kind.
   - Location: `internal/boardengine/doc.go:563-577`.
   - The `# Steps outside a run` section still describes the steps warning as covering only cloning a hub, hub-wide config and tasks on another hub.
   - It says nothing of the refused `lym gate test` calls the warning now names.
   - Evidence: `doc.go:568-577` as read.
3. **MEDIUM · consistency.** The board skill omits the new warning.
   - Location: `plugins/ly/skills/board/SKILL.md:148-155`.
   - The skill agents read to learn when an upsert, `upsert-batch`, `merge` or promote adds a `warning` key lists only the outside-run steps.
   - A body asking a refused gate call now warns too, and the skill gives neither that case nor its ways forward.
   - Evidence: `SKILL.md:148-155`.
4. **LOW · consistency.** Two doc comments in `raddlefile.go` are stale.
   - Location: `internal/boardengine/raddlefile.go:113` and `raddlefile.go:217`.
   - The `FileRaddle` doc says "one line per filed task whose body names a step a run's session is refused".
   - `filedStepsWarning` says "one line per warning task".
   - Through `stepsWarning`, a task now gets up to two lines, and one kind is the gate-call warning.
   - Evidence: `raddlefile.go:113` and `raddlefile.go:217-225`.
5. **LOW · consistency.** The `WriteReport.StepsWarning` doc misstates the gate-call warning.
   - Location: `internal/boardengine/siblings.go:118-121` (the diff's new lines).
   - It says "Each line names those steps or calls as the operator's or the hub orch's".
   - The gate-call line's first way forward is to name a package or one test, which the run itself takes, not to hand the call to the operator or orch.
   - Evidence: the 002 diff, `siblings.go` hunk, and `outsidesteps.go` `refusedGateCallsWarning`.

I created no throwaway repositories.

Tool calls:
1. A grep for callers of `addedStepsWarnings` and `outsideRunStepsWarning`, steps-warning docs in `recordupsert.go`, `raddlefile.go` and `boardserve`, and gate wording in the board skill, `contracts` and `plugins`. The manifest had the definitions but not those helpers' remaining callers or doc lines.
2. A grep of `contracts/orchrole`, `contracts/stencils` and `plugins/ly/skills` for text describing the board's steps warning, plus `raddlefile.go:108-116`. This checked the stencil set and the `FileRaddle` doc, which the manifest lacked.
