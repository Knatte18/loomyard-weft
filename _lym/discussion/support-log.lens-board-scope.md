```yaml
lens: board-scope
outcome: reported
```

Task: check the decision record's fit with the board through the board-scope lens.

**Findings**

1. MEDIUM, D7 and Goal (class `design`): brokered commits run no repository hook, but the entry expects hooks to keep working.
   - The entry body says programs that call git themselves, "such as Go, npm and pre-commit hooks, reach the shim too", and that "The agent notices nothing".
   - D7 says "no hook of the repository runs, as for every git lym runs". Today a tented agent's in-tent `git commit` runs the repository's `pre-commit` and `commit-msg` hooks. Once the commit is brokered, they are silently skipped.
   - This hub's store has only a `post-checkout` hook, so nothing breaks here. Other hubs' repositories can carry commit hooks.
   - The record should state this loss as a bound. Or it can run a repository's commit hooks inside the tent before forwarding: the shim could run them, since the tent can execute them.

2. LOW, D4 (class `design`): the record refuses in the shim what the entry routes through the broker.
   - The entry names `branch`, `tag` and `update-ref` among the write commands that "go through creel's strand broker to lym outside the tent, which … refuses what the run may not do, such as another branch's refs".
   - That wording implies the run may move its own branch's ref by `update-ref`. D4 refuses `update-ref`, every write form of `branch` and `tag` outright in the shim, so even an own-branch `update-ref` is refused.
   - Transcripts show no such use, so this is acceptable. The record should say in D4 that it narrows the entry's list on purpose and why, so the narrowing is not left implicit.

3. LOW, D9 against `autorun-files-read-only-policy` and `area-trial-lyt` (class `decision`): question for the parent.
   - The autorun note records that a start guard refusing tented starts until the policy entries land "would stop every tented start" (decision of agents-never-write-autorun-files, 2026-12-13).
   - D9 adds that kind of guard. It is tied to this run's own policy change, but it still stops every `lyt` agent between this landing and the operator re-approving `_tenter/`, while `area-trial-lyt` is running its steps.
   - Question for the parent: should this landing be timed with the `lyt` trial, and should one request to tenter's hub carry this tenter test-data change together with the autorun note's?

**Goal points of the entry**
- `git` shim first on PATH in every tent: met for LLM sessions (D1). Code runs are excluded and the record argues why.
- Reads pass through to the real git: met (D3, D4).
- Writes go through the broker into lym's commit paths, and lym refuses another branch's refs, deletions and rewrites of pushed history: met (D5–D7). See findings 1 and 2.
- The tent drops its write grants on the shared git directory, as the backstop: met (D8), dependent on tenter (Open risks). Only the code store is covered; the records store goes to a note (D11). The entry says "the shared git directory" and names its `main` damage, so the code store reading fits.
- Programs that call git reach the shim: met for the agent's shells (D1). Hooks: see finding 1.
- The list of git commands agents run comes before the choice of what to forward: met (support log, turn 1).

**Entries, peers and commits checked**
- `closed-area` (P7): no conflict. D11's note fits the project.
- `git-under-tent-f-followup-1aebb4` (E2): no conflict. Quarry's delta git is read-only, so it passes through the shim and does not hit the grants.
- `autorun-files-read-only-policy` (E5): no conflict on what each changes, but both need tenter test-data changes (finding 3).
- `area-trial-lyt` (R2): timing question (finding 3).
- `tented-codex-route` (E1): none.
- Peers `kwinplace-no-use-followup-7ae50c`, `pusher-stall-stack-capture` and `cost-report-role-model`: none. Their changed paths do not touch the broker, the policy or gitexec.
- Parent commits: `lym loom peers` lists none.

**Decision notes**: none exist for this task. Every note was reachable.

**Tool calls**
- `lym board get` for `git-under-tent-f-followup-1aebb4` and `area-trial-lyt`: my context held both bodies only in truncated form.
