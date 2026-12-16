```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the round 2 changes to `decision-record.md` agree with the text around them.

1. **LOW: D4, the refusal sentence ("The refusal names the key and what refused it, its category, the missing entry or the marker").**
   - The list does not cover every bullet above it.
   - `codex.home` and `codex.operator_home` are classified `CategoryNone` in `internal/shuttleengine/codexengine/config.go`. Their refusal therefore has no refusing category, missing entry or marker to name.
   - The whole-module `creel` and `env` refusals have the same gap: they refuse the module, not a key's category.
   - Suggested change: add "or the module or key this list names" to the sentence.

2. **LOW: D4, the Confinement bullet ("as the one exception to that rule, a `configengine.CategoryConfinement` key takes a `--set`").**
   - The list opens with "A `config` write row refuses, before the child runs:", and every sibling bullet names something refused. This bullet names something admitted, so read under that lead-in it says the opposite of what is meant.
   - D5's exception (`shuttle.tenting` set to on) and the tier 0 row "`tenting=true` alone admitted" both depend on this bullet.
   - Suggested change: exclude Confinement keys from the rule bullet, then state the refusal directly, as before. That is a `--set` to a value that confines less than the current one, and any `--unset`.

3. **LOW: D3, the new release-queue sentence ("The order of the sandbox's release queue stays with the sandbox's orch or the operator").**
   - Scope's Out line reads "every write D3's bound excludes", but the new exclusion sits in D3's body, not in its Bound. The Out line therefore does not cover it.
   - Suggested change: move the sentence into D3's Bound, beside "no row starts or stops the sandbox's dobby or orch".

4. **LOW: D6, "both at the task's recorded anchor in its records worktree", against `support-log.md` Q7.**
   - Q7 still says the `records` row reads "the task's records `_lym/` and code worktree `.lym/`". D6 now says the host never reads through the code worktree's links.
   - The support log is in the write surface. If it is meant as a record of the interview only, this needs no change.

I found no disagreement in these places:
- D2's argv rule against D3's rows, and the `loom resume` argv criterion.
- D4 against D5's tenting exception.
- D4's `${env:` marker bullet against D7's environment passthrough.
- D6's steps against the tier 0 and tier 2 `records` criteria.
- The dropped `board queue` row, which no Scope line, criterion or PATTERN line still names.

I made no further tool calls and created no throwaway repositories.
