```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to the decision that asks for it (lens code-scope).

**Decisions**

The board entry's goal points are the answer key. The record holds no `Added after Discussion` entries.

| Decision | Built by |
|---|---|
| G1: read the transcript root of every account the hub lists, and merge one run's sessions | C1, C2 |
| G2: exit nonzero when no named run has a transcript | C3 |
| G3: leave an unpriced session out of the cost medians and outliers | C4 |
| G4: print enough of a fork's id to tell forks apart | C5 |
| G5: correct the transcript path in the stencil | C6 |
| Limit: `tools/forkaudit` is not part of this | Kept, no hunk touches it |

**Changes**

| Change | Traces to |
|---|---|
| C1: default roots `~/.claude` and `~/.claude-account[0-9]*`, and `PROJECTS` as a colon-separated list | G1. Registered accounts always sit at `~/.claude-account<n>` (`accountregistry.go`, `registeredAccounts`), so the glob covers every listed account. The list form follows from one root becoming several. |
| C2: `transcript_files`, its caller loop and the newest-copy choice | G1 (merge) |
| C3: the exit 1 with its message, and the changed `missing.jsonl` wording | G2; the wording is forced by C2 |
| C4: null cost in `retro.sh`, and `median`, `money`, `total_cost` and the outlier test in `figures.jq` | G3. The run sum's `unpriced` and `-` are forced by cost becoming null. |
| C5: `shown_id` and its uses | G4 |
| C6: the transcript path passage in the stencil | G5 |
| C7: the stencil's "the session as `figures.md` names it" | Forced by C5 |
| C8: the test's fixtures and assertions | Forced by C1 to C4 |
| C9: the report preamble and the research index outcome | Forced by `PATTERN-research-preamble` |
| C10: usage records read through one `xargs git show` and one jq (commit 5edcdbc6b) | None |

**Findings**

1. **LOW, scope**, `tools/retro/retro.sh:102-105`
   - **Summary:** The rewrite of the usage-record read from one `git show` and jq per record to one `xargs -r git show` stream traces to no goal point.
   - **Evidence:** G3 needs only the jq expression's `cost: (.cost_usd // 0)` to become `cost: .cost_usd`, which the per-record loop could carry unchanged. The message of 5edcdbc6b gives only the process count as its reason, names no requirement and carries no `Pattern-Departure:` trailer. The change description lists it as an extra ("The script also reads all usage records of a run with one `git show`").
   - **Fix:** Restore the per-record loop with `cost: .cost_usd`. If a test cost budget forced the change, state that reason with its measured figure instead.

No decision is left unbuilt.

**Tool calls:** none.
