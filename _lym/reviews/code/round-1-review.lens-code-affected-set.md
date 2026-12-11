```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each output, cell, message and rule the diff changes, I checked what reads, asserts or describes it.

## Per change: the affected set, covered or not

- **`orchengine.AutonomyTable` and the overview test moved to `beamcli`** (`internal/beamcli/autonomytable.go`, `autonomytable_test.go`).
  - Covered: no reference to `orchengine.AutonomyTable` is left (grep found none).
  - Covered: `PATTERN-autonomy-table` background, PATTERN.md line, overview line 2454 and the test-only-code allowlist in `cmd/lym/testonlycode_linux_test.go` are all updated.
  - Covered: `RenderActions` is now reached from `main` through `autonomyCmd`.
- **New verb `lym beam autonomy`.**
  - Covered: `internal/beamcli/doc.go` entry; `cli.go` registration.
  - Not covered: the beam module entry at docs/overview.md:983, which lists every beam verb.
  - Not covered: the `beam` group's `Short` and `Long` in `internal/beamcli/cli.go`.
  - Not covered: the help's claim that it runs from a task worktree; `runVerb`'s `ResolveBattenPrime` refuses such a worktree.
- **`ActionQueueMove` at full is now orch, reports.**
  - Covered: `boardengine/doc.go:335` and `plugins/ly/skills/board/SKILL.md:216`.
  - Not covered: the verb's own help at `internal/boardcli/cli.go:531`.
  - Not covered: the refusal text at `internal/boardengine/queue.go:129`.
- **`ActionCancel` at full is now orch, reports.**
  - Covered: orch-role run loop step 3 and role-beams.md:90.
  - The battencli cancel refusals hold no operator-only wording, so nothing there goes stale.
- **`ActionSetTriageKeys` at full is now orch, reports.**
  - Not covered: the companion row `ActionProfileOrProject`, which keeps the indirect route to the same triage keys at operator.
- **New rows `ActionSetCapacity` and `ActionSetHubWideKey`.**
  - Not covered: `ActionSetOtherKey`. `beam.max_runs` and `beam.gate_host` are per-worktree or per-task keys (internal/beamsetting/beamsetting.go:3), so the two rows now overlap and disagree at halts.
  - Not covered: the hub-wide write guard in `internal/configcli/hubwide.go:62-76` refuses a beam orch, while the cell reads plainly "orch".
- **`ActionAdopt` at full is now orch, reports.**
  - Covered: orch-role.md:241.
  - Partly covered: the shellguard adopt-take-hold row (`internal/shellguard/rows.go:380`) and overview line 980 keep `--take-hold` the operator's; the row text does not say so.
- **`ActionIntakeByOrch` (new row).**
  - Covered: role-intake.md, orch-role.md:48, SKILL.md:247.
  - Not covered: `internal/heddleengine/glossary.md:16`.
- **`ActionTaskFromNote` (new row).**
  - Covered: role-triage.md and board-policy.md.
  - Not covered: SKILL.md:239.
- **`ActionProjectOrWide` at full is now orch, reports.**
  - Not covered: the module's triage instruction `contracts/stencils/autonomy/autonomy-kind-triage.md:6`.
- **Orch prompt contract: the orch now also reads the table, not only the module's mail.**
  - Covered: orch-role.md:6-7 header, `PATTERN-autonomy-module` background, overview line 2394.
  - Not covered: `internal/orchengine/doc.go:49-50`.
- **Declared PATTERN changes:** the directive declares none, so nothing to check.
- **Commit messages and departures:** the range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none are needed. The moved test keeps its assertions.

## Findings

1. **MEDIUM, consistency.** `internal/boardcli/cli.go:531` and `internal/boardengine/queue.go:129`: the `lym board queue` help and its refusal text still say "only the operator, or the orch on the operator's word, orders the queue". That contradicts the queue-move cell at full. The diff updated the package doc (`boardengine/doc.go:335`) and the skill (SKILL.md:216) but not the text the verb prints.
2. **MEDIUM, consistency.** `internal/beamcli/autonomytable.go:325`: the help says "It runs from the prime, a beam or a task worktree", and `_lym/landing/summary.md` repeats it. `runVerb` calls `battencli.ResolveBattenPrime`, which refuses any worktree that is neither the prime nor a beam (`internal/battencli/refusal.go:57-61`), so the verb fails from a task worktree.
3. **MEDIUM, design.** `internal/stopclass/actions.go`, `ActionSetCapacity` against `ActionSetOtherKey`: `beam.max_runs` and `beam.gate_host` are per-worktree or per-task keys (`internal/beamsetting/beamsetting.go:3`). The existing row "set any other per-worktree config key or `run_settings` key" already covered them at halts as orch. The new capacity row says operator at halts. The two rows now disagree for the same key, and halts is narrowed, which the record never asked for.
4. **MEDIUM, design.** `internal/stopclass/actions.go`, `ActionProfileOrProject`: the row still keeps the operator at full for giving an entry a profile or project whose chain sets a triage key. `ActionSetTriageKeys`, setting those same keys directly, is now orch at full. The indirect route stays stricter than the direct one, so the companion row was not brought along.
5. **LOW, consistency.** `docs/overview.md:983` and `internal/beamcli/cli.go:38-45`: the overview's beam module entry enumerates every beam verb but omits `lym beam autonomy`. The `beam` group's `Short` and `Long` omit it too. The repository's rule is that docs for a CLI change land in the same diff.
6. **LOW, consistency.** `internal/orchengine/doc.go:49-50`: it still says "the role carries no level text, and the autonomy module's mail to the orch carries the instruction a level asks for". The orch role now has the orch read its powers from `lym beam autonomy`, and the role names levels in its rules (orch-role.md:6-7, :69-84).
7. **LOW, consistency.** `contracts/stencils/autonomy/autonomy-kind-triage.md:6`: "A note that needs a project or profile `wide` stays a note" conflicts with `ActionProjectOrWide`, now orch, reports at full. This is the module's own instruction at full, and the orch acts on it over the table, so the widened cell never takes effect for triage.
8. **LOW, consistency.** `internal/heddleengine/glossary.md:16`: the intake agent is "opened … by `lym board intake start` on the operator's word". That is unlevelled, and it contradicts `ActionIntakeByOrch` at full.
9. **LOW, consistency.** `plugins/ly/skills/board/SKILL.md:239`: "Only the operator decides what becomes a task." follows the line that exempts the orch roles, so an orch reads it as binding. It contradicts `ActionTaskFromNote` at full and names no level.
10. **LOW, consistency.** `internal/configcli/hubwide.go:62-76`: hub-wide config writes are refused from any worktree but the prime, and from a session name carrying a slug, so a beam's orch is refused. The new cells `ActionSetHubWideKey` and `ActionSetCapacity` read "orch, reports" with no such limit.
11. **LOW, consistency.** `internal/stopclass/actions.go` (`ActionAdopt` text) against `internal/shellguard/rows.go:380`: the row "take runs over from another machine with `lym adopt`" gives the orch adopt at full. It does not say that `--take-hold`, the only way in while another machine holds the hub, stays denied as "the operator to decide" (also overview line 980).

## Tool calls

1. Grep for `AutonomyTable` refs, "as at off" phrasing, the orchengine render-contract docs, and docs listing beam verbs: none of these were in my context.
2. Read `internal/beamcli/cli.go:30-46` (the beam group's `Short` and `Long`) and grepped for stale orchengine refs in stopclass and pattern files, and for other tests of the new verb: not in my context.

I created no throwaway repositories.
