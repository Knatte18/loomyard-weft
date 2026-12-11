```yaml
lens: guard-reach
outcome: reported
```

guard-reach: check that each guard, refusal or branch a card adds can be reached, and whether its guarded site recurs unguarded.

**Per guard, reachable or not**
- Card 3, `ReadEscalationFacts` fallback (`at_hard_cap` taken from `awaits_operator` on an older record): reachable for a record written before the upgrade. The mark is written only at the hard cap (`bouncer.go:1779`), so the state can occur.
- Card 3, `ExtraRoundOpen` closed on `!facts.AtHardCap`: reachable for a round below the hard cap.
- Card 3/8, `HardCapOperatorAlone`, the Bouncer's hard-cap mark: reachable at `full` under an `accept-held@full: held` override, an unread level or an unread override place. The same site recurs in `decideVerbs` (`bouncerdecision.go:355`), but through the same hook, so it is guarded.
- Card 3/8, `SpentBudgetEscalates` (asks `blocking-escalate`): reachable at `full` and when the level does not read.
- Card 4, `Decide` rules 1–5: each is reachable. Rule 3 (unread place) is reachable through card 6's lookup and card 7's readers. Callers of rows closed to overrides never carry an override or an unread place, and rule 2 makes that harmless.
- Card 5, `checkAutonomyCell` on a fresh `--set` (name that does not parse, closed cell, disallowed verdict): reachable. Before the write the check is nil, after it the check errs, so `newLoadFailure` refuses.
- Card 5, the same check on a later write to a file that already holds a bad entry: **not reachable** (F1).
- Card 5, Guard category refusing the key in `run_settings` and run profiles: reachable through `checkLocalDocument` (`runsettings.go:96`, `:270`).
- Card 6, unread places (absent beam, `AbsentParents`, a file that does not parse, `autonomy_cells` that is no map): each reachable, by an absent worktree, a ParentOf parent absent here, or a hand edit.
- Card 7, `cellFailures` warning: reachable whenever a reading holds a refused override or an unread place.
- Card 7's claim that an unread level never reaches `RoundHeld`: holds in practice. `heldRoundReading` reads the level separately from `holdsAt`, so a read that fails between the two narrows to `held`, which is the safe side. No finding.
- Card 8, the `acceptHeld()` gate at `drive.go:822`: reachable under an override or an unread place. At `full` with no override it now skips the mark, as D2 intends.
- Card 10, `acceptHeld`'s three causes (unread level, unread place, override): each reachable through `circlingDeps.autonomy` carrying card 7's reading. In the tier1 step with an unparseable Bolt file, the pair's own file decides the level, so the level still reads.
- Card 10, `circlingWayExtraRound` hand-on branch and `RoundHeld` note: reachable under an override or an unread place.
- Card 11, `refuseTaskStrandCellWrite`: reachable. `dispatch` sends both `--set` and `--unset` through `setModule` (configcli.go dispatch lines 33, 36), so the guard placed before `setModule` covers both. The editor path recurs unguarded, but `dispatch` refuses it without a terminal (`noTerminalRefusal`), so the stated bound holds. The default layer keeps `refuseHubWrite`.
- Card 12/13, rendering of narrowed and overridden cells, and `renderFiles` with `TableKeys`: reachable.

**Findings**

F1 — BLOCKING — class: design — location: card 5 (`05-autonomy-cells-config.md`), Intent "The check" and Tests row 2
- Summary: card 5 says a write refuses a file that already holds a disallowed override ("so does the check of a file holding one on any later write"), and its second `TestConfigOverRealHub` row seeds the Bolt `beam.yaml` with `queue-move@full: lym` and expects `--set autonomy=off` to be refused. That refusal cannot fire through the current write path.
- Why: every `--set`/`--unset` checks through `newLoadFailure(module, before, after)`, which refuses only a failure the file did not already have (`if after == nil || (before != nil && before.Error() == after.Error()) { return nil }`). The seeded entry makes `CheckWrite` fail with the same error before and after the unrelated write, so the write is taken.
  - Prime (default layer): `writeHubWide` → `checkHubModule` → `checkModuleWrite`, then `newLoadFailure`.
  - Worktree and local layers: `setChecked`, then `newLoadFailure`.
- Effect: the refusal D8 asks for ("So does the config check on a file holding one"; D8 acceptance: "the config check of a file holding one") is unreachable, and card 5's planned row fails.
- Evidence: `internal/configcli/configcli.go:391,396,405-409,414-419`; `internal/configcli/hubwide.go:386` and the `writeHubWide` body (`before := checkHubModule`, `newLoadFailure(module, before, checkHubModule(...))`).
- Fix: card 5 makes the `autonomy_cells` check refuse whenever `CheckWrite` finds a disallowed entry, not only a new one. For example, run `checkAutonomyCell` over the stack outside the before/after comparison in `setChecked` and `checkHubModule`, adding those two members to card 5's targets. Otherwise card 5 drops the seeded row and the "any later write" claim, and names which check refuses a file holding one.

Tool calls:
1. `configcli.go:398-480`, the `checkWrite`/`setChecked`/`setHubWide` names and `checkLocalDocument` callers: to trace which write paths run `CheckWrite`, which the manifest did not cover.
2. Callers of `checkModuleWrite`, the `writeHubWide` check lines and `newLoadFailure`: to confirm the refuse-only-a-new-failure rule on the hub and worktree paths.
3. `layerFile` and `dispatch`'s set, unset and editor branches: to confirm card 11's guard covers both write flags and that the editor path needs a terminal.

No throwaway repositories created.
