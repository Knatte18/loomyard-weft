```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran concrete inputs through each changed function and branch from the context I already hold.

**Cases run**
- `stopclass.Decide`:
  - Unread level answers `row.unread`. Correct.
  - An unknown level panics. Correct.
  - A closed cell answers the shipped verdict under every override and unread place. Correct.
  - An unread place answers `allowed[0]`, which is `held` for `accept-held@full` and `operator` for the other cells. Correct.
  - An allowed override applies. A disallowed one, such as `held` at halts or `lym` anywhere, falls to the shipped cell. Correct.
- `AllowedOverrides` and `everyVerdictIsAnAsk`:
  - Rows with a `lym`, `none` or `setting` cell are closed. Correct.
  - `noOverride` rows (`set-autonomy`, `profile-or-project`, `end-review`) are closed. Correct.
  - Only `accept-held@full` allows `held`. Correct.
- The cell table matches D2/D3: the moved cells, the `reports` flags, `blocking-escalate` at `none, none, lym` with unread `lym`, and `accept-held` unread `held`. Correct.
- `ResolveCells` and `RenderActions`: the row/level indexing `resolved[i*levels:…]` matches the iteration order, and a zero reading renders the shipped table. Correct.
- `LookupAutonomyCells`:
  - Entry places are skipped, so task worktrees are never read. Correct.
  - Absent beams, absent parents and a file that doesn't parse are unread. A missing file sets nothing. Correct.
  - The nearest place wins per cell, and a refused entry reads as unset so a farther place can still decide the cell. Correct.
  - `autonomy_cells: {}` and a null value are no-ops, and a non-map is unread. Correct.
- `checkAutonomyCell` and `CheckAutonomyCells`: an unparseable name, a closed row, a non-string value and a verdict outside the allowed set are each refused with a way forward. Correct.
- `hubgeom.autonomyWithRefusal`: a failed chain build or level read returns `Read` false with no overrides. A good read adds the cells and warns once per episode. Correct.
- Bouncer hooks:
  - Spent-budget escalation asks `blocking-escalate == lym`. Correct at off and halts (none), at full (lym) and at an unread level (fail-closed `lym`).
  - Hard-cap mark asks `accept-held == held`. Correct, since full now reads `orch`. An unread level or unread place gives `held`.
  - `atHardCap` is recorded for a new record and read back as `AtHardCap || AwaitsOperator` for an old one. Correct.
  - `ExtraRoundOpen` now keys on `AtHardCap`, and `AwaitsOperator` keeps its rule. Correct.
- `loomcli.acceptHeld`:
  - Each of the three causes (unread level, unread place, override) gives its own cause and fix. Correct.
  - The unset command picks `--layer default` when the source equals `primeBeamFile`. Correct, provided `ConfigDirs(target).Board` equals the `at.Board` the lookup reads.
  - `extraRoundWay` and `grantExtraRound` with `Read` false give "hand the stop on" and no panic. Correct.
- `refuseTaskStrandCellWrite`: refused only for beam, a cells key or entry, the worktree layer, a slug-bearing strand that is not an orch. An orch, no strand and other layers pass. Correct.
- `resultRefusal`: it runs after the load check in `setChecked` and rolls back. It runs in `writeHubWide` before rollback handling. Correct.
- `sheddriver.autonomy()` with a nil seam answers off, read. Correct.
- `slackcli` and `slackengine` removal: no remaining reader of the removed seam in the diff. Correct.
- `boardengine.addAutonomyPage`: written only when `TableKeys` is non-empty, and the link is added only for the root cell. Correct.

**Findings**

1. **MEDIUM, design.** The hard-cap operator-alone way forward is wrong for an unread level. `internal/shedadapters/bouncer.go`, `operatorSettles` (about line 1803), with `decideVerbs` in `bouncerdecision.go` (about line 354).
   - `HardCapOperatorAlone` is true for an unread level too, because `accept-held` answers its unread verdict `held`.
   - `operatorSettles` and the `decideVerbs` "none while…" line only name the `accept-held` override or a beam.yaml that does not read.
   - They never name the unread `beam.autonomy` value, which the old text did.
   - So the Reason, notice and brief point the operator at the wrong fix. `circling.go`'s `unreadLevelFix` already shows the right wording.
   - Evidence: `bouncer.go` diff hunk at @@ -1800; `bouncerdecision.go` @@ -353.

2. **LOW, design.** A beam's own override is skipped when the board has no entry for the slug being read. `internal/hubgeom/tasksetting.go:101`.
   - In `parentOfChain` the head place is `Entry: head`, and `LookupAutonomyCells` skips every `Entry` place.
   - A beam worktree read under its own name, with no board entry, therefore never reads its own `beam.yaml`. Its parents' files are read.
   - The board path (`TaskSettingChainFromBoard`, lines 71-78) marks a beam `Entry` false and does read its file.
   - Unverified: how often a beam lacks a board entry in practice. The tests cover only the on-board case.

3. **LOW, consistency.** `ResolveCells` can mislabel why a cell holds its verdict. `internal/stopclass/cells.go:735-738`.
   - While a place is unread, `Decide` ignores overrides and answers `allowed[0]`.
   - When an override's verdict happens to equal `allowed[0]`, the first `switch` case matches, so the display says "set in &lt;source&gt;" instead of "narrowest while &lt;place&gt; does not read".
   - Evidence: `Decide` order at `actions.go` diff lines 515-520, against the case order at `cells.go` lines 733-739.

4. **LOW, design.** `AUTONOMY.md` and the JSON show the shipped table when the root's level did not read. `internal/boardengine/autonomypage.go:34-44`, fed by `hubgeom.BeamModes` (`rootCells, _ := AutonomyWithRefusal`).
   - A `Read` false reading carries no overrides and no unread place, so `ResolveCells` renders the shipped cells, not the unread verdicts. Nothing on the page says the level did not read.
   - Whether the board render should surface that is unclear.

**Tool calls**
1. Read `internal/hubgeom/tasksetting.go` lines 1-140. The diff shows only a one-line hunk of it, and I needed to know how the head and beam places are built for the `Entry`-skip check in finding 2.

I created no throwaway repositories.
