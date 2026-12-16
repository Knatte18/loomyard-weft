```yaml
lens: interactions
outcome: reported
```

Interactions lens on the decision record and support log: four findings (three MEDIUM, one LOW); no pair of decisions undoes another.

**Findings**

1. **MEDIUM — D4 × D5 (and D3's repeatable `--set`): the D5 exception has no exact form.**
   D5 admits "a `config shuttle --layer default --set tenting=true`" on an untented sandbox. D3 lets `--set` repeat and also admits `--why`.
   A request such as `--set tenting=true --set <another shuttle key that is no Executable key>` meets D5's wording and passes D4, since D4 refuses only Executable, Sourced file and lowered Confinement keys. That other key then gets written on an untented sandbox.
   - Evidence: D3 says "`config <module>` with `--set`, `--unset`, `--layer default|worktree|machine` and `--why`". D5 says "save a `config shuttle --layer default --set tenting=true`".
   - Fix: D5 should admit exactly one `--set` of the Confinement key to on, plus `--why`, and nothing else in the same request. The tier 0 criterion should add a row for the mixed request.

2. **MEDIUM — Constraints fact × D2/D4/D7: the stated fact about `configcli` is wrong.**
   The record says a per-worktree module's default-layer write in the prime passes no sandbox check. In `configcli.go`, every `LayerDefault` and `LayerMachine` write, edit or set, calls `refuseHubWrite`, whatever the module. That covers `shuttle` too, so `hubWriteRefusal` runs, with its sandbox permit, its `creel` refusal and its prime check.
   - The design holds either way, because D7's child carries the caller's strand name and that guard permits it.
   - The Constraint and the clause "which D2's placement and D4 now cover" rest on a false premise.
   - Fix: restate the fact. The guard runs on every default-layer and machine-layer write.

3. **MEDIUM — D3 × D7: D3 admits flags the child always refuses.**
   D3 admits `board promote --account`, and `--recipe` there may count as a profile change. D3's own rationale says `internal/boardcli/runsettings.go` refuses a task session's account change, and D7 sets the child's strand name to the caller's task strand.
   - Evidence: `refuseRunSettingsCaller` refuses "a run_settings, profile or account change" from any slug-bearing session that is no orch.
   - Fix: drop `--account` from D3's row. Check whether `--recipe` counts as a profile change; if it does, drop it too.

4. **LOW — D3 × D7: `--layer worktree` in the prime has no file to write.**
   D3 admits `--layer worktree` for config writes, and D7 runs config rows in the prime. The prime has no worktree layer (PATTERN-config-layers: the prime's tracked config is the Bolt file).
   - Fix: limit config rows to `--layer default|machine`.

**Pairs checked**

- D1 local path × D2 placement: held. Outside a tent the permit reads the strand name from the environment, but that caller is unconfined anyway. An untented orch is refused both ways, since `Permits` needs a task slug.
- D1 × D7 (local runner environment and cwd): held.
- D2 × D7 (child strand name = placed caller → child's `RunMayWrite`): held.
- D2 × D6 (records read placement): held.
- D3 × D4 (config rows × key categories, machine layer included): held; see finding 4 for `--layer worktree`.
- D3 × D5 (writes gated by tenting, reads always pass): held. One side note: `tender pause` is refused on an untented sandbox even though pausing lowers risk. That is a choice, not a contradiction.
- D3 × D7 (`board promote --account` and `--recipe`): broken (finding 3).
- D4 × D5 (lowering refused, raising admitted on an untented sandbox): held for the plain case, broken for the mixed request (finding 1).
- D5 × `shuttle.tenting` read at the default layer: held. The Confinement category closes the key to every other layer.
- D6 × D7 (in-process read, output cap shared): held.
- D7 × the keep-warm cap × D6: held, since D6 has no child.
- D4 "no dobby start" × Goal "starting runs" × Open risk (dobby down): held; the gap is stated.
- Constraint "text reaches untented prime sessions" × D5: held; the record states the gap.
- Constraints fact on `configcli` × D2/D4/D7: broken premise (finding 2).
- Acceptance criteria × decisions: every id is covered. The tier 0 table lacks the mixed `--set` row (finding 1).

**Tool calls**

- Grepped `internal/configcli` for strand-name and default-layer guards, to check the Constraint's claim; my context had only `hubWriteRefusal`, not its callers.
- Read the guard spans of `configcli.go` and `hubwide.go`, to see which layers call `refuseHubWrite`; my context lacked those call sites.
