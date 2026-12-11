```yaml
lens: fix-consistency
outcome: reported
```

Task: check, through the fix-consistency lens, that the round-2 fix agrees with the sibling decisions, criteria and cross-references it touches.

1. **MEDIUM.** D7's new opening clashes with D8's first sentence.
   - Changed text: "Every check start lym makes outside a tent runs the guarded-path probe and the connect and bind check below, whatever its caller".
   - Sibling text, unchanged in D8: "Outside a tent no verb asks the broker, no check of D7 runs, and every verb reaches reed in-process as today".
   - Problem: the check starts D7 now names include host-side ones (a host verb's launch, reed's resume through `RevivalWrap`, and a code-run confinement resolved outside a tent). Each of these runs outside a tent with the switch on, which is exactly where D8 says no check of D7 runs.
   - D8 should limit itself to the broker path, or to the switch being off.
2. **LOW.** D1's Bound still credits D7's guard on creel's socket to the launch check alone.
   - Sibling text, unchanged: "what keeps an in-tent daemon off creel's socket is the launch check".
   - D7 now runs that probe at every check start: launch, revival and code-run confinement. D1's wording is stale against that.
3. **LOW.** The new broker run directory has no matching line in Constraints.
   - The Constraints entry on `PATTERN-lym-files` names only D2's identity record as per-worktree state kept under the per-user lym state directory, and as carrying the Pattern-Departure trailer.
   - D5's new "broker run directory, a named `internal/lymdirs` directory (new) under the per-user lym state directory" holds per-run state, so it is the same kind of departure. The constraint does not mention it.
4. **LOW.** D5 now uses "directory" for two different places.
   - It adds "Each brokered run has a directory of its own under the broker run directory", but keeps "The broker answers at once with the run's id and directory."
   - A reader cannot tell whether the answer gives the shuttle run directory under `.lym` or the broker run directory. The join in D6 and D5 depends on which one it is.
5. **LOW.** No acceptance criterion covers D3's new reconcile rule.
   - New rule: "reed's reconcile therefore also counts a pane as tracked when a live identity-record binding on its server names it".
   - The tmux-tier criterion covers only the `paneId` rewrite followed by an `end`. Nothing covers a `reed.json` edit that makes reconcile clear a binding, by a conflict or a removed entry, and then reap a pane a record binds.
   - R2's walk-through needs that case: a task getting its run's loom driver pane reaped. A wrong reap kills a live strand of the run.
6. **LOW.** The `loom-step` request carries a field that D5's general rule says a gated start does not carry.
   - D5 says a gated start "names one of a closed set of kinds and its target, and carries no spec field and no prompt". `loom-step` is "one `--until-stop` step of the target run with the arbiter attempt it consumes".
   - The attempt is a field beyond kind and target, and neither D3 nor D5's request-form sentence names it.

Further tool calls: none; my context held everything this lens needed.
Throwaway repositories created: none.
