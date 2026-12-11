```yaml
lens: fix-proposal
outcome: reported
```

I challenged each reviewer proposal the fixer carried out (F1–F4). Only F1's third rewording fails. I made no throwaway repositories.

1. **MEDIUM. Text:** `docs/overview.md`, the third F1 rewording: It also holds the `friction` key, `skipped` for every run, since no run reflects its friction notes.
   - **Summary:** "`skipped` for every run" claims something the code does not do. The key is the empty string whenever no AfterStep hook runs, and the dropped "when non-empty" qualifier was what covered those runs.
   - **Evidence:**
     - `internal/loomcli/arm.go:501` is the only place that sets an `AfterStep` hook.
     - `internal/shedverbs/step.go:101` says friction is "the empty string when the hook is nil".
     - `internal/shedverbs/step.go:189` says friction is "the empty string where no step ran".
     - `internal/shedverbs/step.go:213-232` shows the short envelopes carry friction "only when non-empty".
     - So a run armed by a recipe CLI other than loom, such as a batten run driven through `lym shed step`, has an empty `friction` key, and so does an envelope where no step ran. Neither is `skipped`.
   - **Fix:** say the key is `skipped` for every loom run that steps, or keep the "when non-empty" qualifier.

2. **No finding on F1's other two rewordings (lines 713 and 1675).** Every remaining `lym selfreport create` instruction is addressed to an agent, either the orch role (`contracts/orchrole/orch-role.md:196`) or the autonomy notice. The sentence already covers that with "run by the operator or by an agent". The reflection stencil still asks for filing, but no row spawns that agent.

3. **No finding on F2.** The added assertions match `buildReflectionSpec`. The codex row resolves Model and Effort to "sonnet" and "high" as well, and the gate run shows all three rows passing.

4. **No finding on F3.** The exemption pattern stays and only the sentence changed. Archives from earlier runs still exist, so the sentence is true.

5. **No finding on F4.** No test pins the `## Filing` text, and the stencil carries no content hash that would go stale.

Tool calls my context lacked:
- I grepped `selfreport create` across contracts, internal and cmd, and read `loomAfterStep`, to check F1's "no automatic caller" claim and the envelope's friction source.
- I read the envelope builders in `internal/shedverbs/step.go`, to check when the friction key is empty or omitted.
- I grepped every `AfterStep` wiring, to learn which recipes set the hook.
- I listed the files that use `shedverbs` and the selfreport mentions in `docs/overview.md`, to find the non-loom arms.
- I grepped `Hooks` and `AfterStep` in `internal/shedcli/cli.go`, to check whether the generic shed CLI wires a hook.
- I read the stencil header and grepped tests for the Filing text, to check whether anything pins the F4 line.
