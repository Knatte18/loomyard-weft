```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked what the diff's changes force outside the lines it touches.

**Affected set, per change**

- **`hubissues.Open` / `hubissues.New` take a variadic `trustedLogins`.**
  - Production callers are `boardcli/cli.go:75` and `beamcli/dobbyintake.go:108`. Both are covered.
  - The tier4 helper at `hubissues_realgithub_test.go:47` keeps its own token-only verdict. It still compiles, since the parameter is variadic.
  - The doc comments in `hubissues/doc.go` and `hubissues.go` are updated. Covered.
- **The trust wording changes from "other than the hub's own" to "does not trust / trusted logins".**
  - Updated: `role-intake.md`, `beam-template-intake.md`, `overview.md` (intake paragraph and the `vet-issue` row), `boardcli/intake.go` help, `boardcli/doc.go`, `boardengine/doc.go`, `intake.go`, `intakeguard.go`, `task.go`, `intakeagent/record.go`, `dobbyengine/doc.go`, `dobbyengine/template.yaml`, the `stopclass` row and its constant doc, and the board `SKILL.md`. Covered.
  - A search for the old wording found no stale site. The remaining "outsider" wording in `intakeagent/doc.go`, `boardcli/intake.go` and `dobbyengine/triage.go` is generic and still true.
  - `contracts/stencils/autonomy/autonomy-kind-intake.md` names no account rule, so it is still accurate.
  - No test asserts the `WaitsForVetting` message text, so none goes stale.
- **New key `board.intake_trusted_logins`: `Config` field, key constant, `CategoryGuard`, template line.**
  - `TestModules_EveryTemplateKeyClassified` is satisfied because the key is classified.
  - `configreg` `LocalKeys` is derived from the categories, so it needs no edit.
  - `template_test.go` and `config_test.go` gain rows.
  - The PATTERN-config-layers Guard category fits, since the key hollows the vetting gate. Covered.
- **Key-name rendering.** The diff uses `configengine.KeyName("board", …)` in `boardengine/keynames.go`, `boardcli` `boardKeyName` and `hubgeom/autonomytable.go`. No named constant for the board module exists; the `"board"` literal is the established form (`boardengine/keynames.go:9,14`, `config.go:274`). No finding.
- **`stopclass`: `KeyIntakeTrustedLogins`, plus a `%s` key in the `vet-issue` row.**
  - The key map in `hubgeom.AutonomyTableKeys` is updated. Its consumers (`beamcli/autonomytable.go:141`, `hubgeom/beammodes.go:80` and two tests) all go through that one map. Covered.
  - The rendered overview table row is updated, and `TestOverviewAutonomyTable_MatchesTheRenderer` holds it.
  - The `stopclass_test.go:197` row for `vet-issue` is unchanged, and its verdicts are unchanged.
  - The role and skill rule under PATTERN-autonomy-table is not met; see finding 1.
- **`configcli` guard `refuseAgentTrustedLoginsWrite`.**
  - `configcli/doc.go` is updated.
  - The integration test gains rows for the orch-refused and operator-allowed cases.
  - No overview section lists `lym config`'s write guards; the one new overview line is enough.
  - The guard does not ask the settlement table; see finding 2.
- **Commit messages and departures.** There is no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer in the range, and none is required for these changes.
- **Declared PATTERN changes.** None are declared.
- **Stencil wording.** The `beam-template-intake.md` edit only widens who is trusted and drops no rule. Covered.

**Findings**

1. **BLOCKING, consistency.** `contracts/orchrole/role-intake.md:40` (new lines 38–42), and `plugins/ly/skills/board/SKILL.md:286`.
   - The new role text "Only the operator sets that key, and `lym config` refuses it from your session." leaves a step to the operator. It does not name the table row by id or point at `lym beam autonomy`.
   - The diff itself puts this key under the `vet-issue` row (`stopclass/actions.go:487-489`). That makes the sentence a hand-written copy of that row's operator cell.
   - PATTERN-autonomy-table ("The orch reads the table, and no prose restates it", `pattern/PATTERN-autonomy-table.md:300-303`) requires such a rule to name the row by id.
   - The board skill's new "which only the operator sets" has the same gap.
   - Fix: say that setting the key is the `vet-issue` row's step in `lym beam autonomy`, and keep the plain fact that `lym config` refuses the write from agent sessions.
2. **MEDIUM, design.** `internal/configcli/hubwide.go:1000-1021` (`refuseAgentTrustedLoginsWrite`).
   - The diff makes setting `board.intake_trusted_logins` part of the `vet-issue` action (`actions.go:489`). Yet the one Go site that gates that action decides from the environment marks alone and never asks `stopclass.Decide`.
   - PATTERN-autonomy-table (`pattern/PATTERN-autonomy-table.md:284-285`) says a site that acts on an action asks `Decide` and maps the verdict.
   - The outcome matches today, because the row is operator at every level with `noOverride`. Still, the guard keeps a second copy of the row's answer.
   - Fix: either have the guard read the row's verdict for the orch case, or take the key out of the row's `keys` and keep the row text about vetting only.

**Tool calls**

1. Searched the repo for the old trust wording, for tests asserting `WaitsForVetting`, and for `vet-issue` sites. The diff showed only the changed lines, not stale sites elsewhere.
2. Read the remaining hits, the autonomy-kind-intake stencil and the "outsider" wording sites, to judge whether each is stale.
3. Listed the skills and the `"board"` module key-name usages, to check for a board module constant and to identify the board skill.
4. Listed the consumers of `AutonomyTableKeys` and every file naming the new key, to check the key-map coverage.
5. Searched `overview.md` and `configcli/doc.go` for the write-guard text, to check whether a guard list needed the new guard.
6. Searched the `lym config` guard lines in `overview.md` for the same reason.

I created no throwaway repositories.
