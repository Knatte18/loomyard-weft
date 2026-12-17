```yaml
lens: board-scope
outcome: reported
```

Lens board-scope: checking how well the decision record and support log fit the board entry, its peers and the other board entries.

**Findings**

1. MEDIUM, class `decision`, D8 and Open risks: the record declines entry aim 2 (moving reads in process) and the "Discussion settles" point that asks which reads move.
   - Evidence: the entry's Aim 2 asks for reads of refs, HEAD, branches, worktrees and config to run in process. D8 answers that none move, because the code already reads them in process or the boundary rule pins them to git.
   - The answer rests on evidence, but it changes a goal of the entry. Only the parent can accept dropping or rewording aim 2.
   - The record already raises this as an open risk, so the fix is to keep it there and have Discussion-Review route it to the parent.
   - Question for the parent: is aim 2 met by "already in process", or does the entry want another read moved?

2. MEDIUM, class `design`, D10 and the acceptance bullet for D10 clash with `gate-package-rat-followup-6a6f0c` (T6).
   - Evidence: T6 adds counted process starts and counted timer waits to `internal/testkit`. Its body says newly counted operations raise package counts over their ratchet baselines, and that the baselines are then raised with `lym gate baseline raise`.
   - If T6 lands before task G, `internal/loomcli`'s process and sleep counts go up under the new counters. D10's processes and sleep figures would then be measured on a different counter. Its line "no `lym gate baseline raise` names `internal/loomcli` in any of the seven tasks" would also clash with T6's raise.
   - Fix: state that D10's figures are measured under the counters in force at this record's base. A rise that T6 itself states is T6's and lies outside these tasks.

3. MEDIUM, class `decision`, Open risks and D5/D7: overlap with `run-machinery-core` and `autonomy-two-levels`. This is a design conflict, not only a shared file.
   - Evidence: `run-machinery-core` removes "every accept-held branch" and rewires the Bouncer predicates at `internal/loomcli/wiring.go`, about 110 lines in loomcli. D5 moves the rules in `wiring.go` into loomcore, and the inventory lists circling's accept-held reading as a rule still inline in loomcli.
   - If task D moves the accept-held or Bouncer-predicate logic first, `run-machinery-core`'s file and line references no longer hold. If `run-machinery-core` lands first, D5 must not move rules that are gone.
   - The record raises this as an open risk. Keep it and phrase it as a question for the parent: should tasks D and F depend on `run-machinery-core`, and on `autonomy-two-levels` for its loomcli changes?

4. LOW, class `scope`, D9: the record keeps tier0 unit tests in `internal/loomcli` that drive unexported helpers.
   - Evidence: entry aim 3 says "The remaining CLI tests are broad flow tests that drive only the exported verbs". D9 keeps the "Tier0 tests of `internal/loomcli` that build facts by hand and run no git".
   - This narrows the goal point to tier1 and tier2 tests. That is defensible, since those tests run no git, but the record should state the narrowing in Auto-mode assumptions so it is not silent.

5. LOW, class `scope`, D3 and D4: they put new tier0 rows in `internal/landingshed` and `internal/runpusher`, while aim 1 names `internal/loomcore` as the core.
   - These rules are owned by those engines, so this is consistent with ownership and the test-economy rule.
   - D11's background points to it, but the record states no assumption that aim 1's "loomcore" covers rules owned by those engines. Add one line to Auto-mode assumptions.

**Goal points of the entry**

- Aim 1, rules into a pure `internal/loomcore` with table tests that run no git, with the CLI keeping reads and effects: met (D3–D7). Rules owned by landingshed and runpusher stay there (finding 5).
- Aim 2, reads in process: not met. It is declined with evidence (D8, finding 1).
- Aim 3, broad flow tests through exported verbs, a test that asserts a core row's rule deleted, and the builder cap dropped: met (D9, D10/G). The tier0 narrowing is finding 4.
- No recording or replay: met (Constraints).
- Settles which rules move, grouped one family per task: met (D1, D3–D7).
- Settles which reads move and which stay: met as an answer (D8).
- Settles a git-call count per family through the cost line: met (Constraints, measured 2026-12-17).
- Settles a target per tier in git calls, processes and sleep: met (D10), with the counter caveat in finding 2.
- Settles the tasks with `depends_on` and no shared files in parallel: met (D1).
- Done when, the record holds the plan: met.

**Entries, peers and parent commits checked**

| Item | Result |
|---|---|
| `test-git-call-sources` (T9) | No conflict. It excludes loomcli, and the record's Scope leaves the hubforge template build cut to it. |
| `test-prune-heavy-followup-e53fa5` (gatecli) | None |
| `gate-package-rat-followup-6a6f0c` (T6) | Conflict, finding 2 |
| `gate-speed` project | None |
| `run-machinery-core` | Conflict, finding 3 |
| `autonomy-two-levels` | Conflict, finding 3 |
| Peer `lymnet-farm-layer` | None. Its changed paths include no `internal/loom*` file. Its PATTERN edits are other entries, so the overlap is bookkeeping only. |
| Peer `farm-boot-restart` | None |
| Parent commits | None listed by `lym loom peers` |

**Decision notes**

- A search of `lym board list` found no `Decision for loomcli-test-restructure:` note.
- The record holds no `Added after Discussion` entries.

**Tool calls**

- `lym board list | grep 'Decision for loomcli'`: my context's board list was truncated in the preview, so I checked whether a decision note for this task exists. It found none.
