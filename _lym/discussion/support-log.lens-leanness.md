```yaml
lens: leanness
outcome: reported
```

Task: a leanness review of the decision record and support log, looking for content to move or cut.

1. **LOW** — `## Auto-mode assumptions`: each bullet repeats a decision almost word for word.
   - Evidence: the top-level field and the `run_settings` refusal repeat D1, resolving once at creation repeats D5, a resolve at each launch repeats D6, the map shape repeats D4, the status line on `default` repeats D7, and the beam refusal repeats D1.
   - Fix: keep each bullet to one clause that names its decision id and says it was a self-pick. The question ledger already holds the reasons.
2. **LOW** — `## Constraints` duplicates D2. The bullet "A dobby tick builds each run's chain from the board it read once; D2 adds no board read per key" repeats D2's "built from one read of the board per chain, never one per key". The first Notes bullet then repeats it a third time.
   - Fix: keep the bound in D2 and the tick hint in Notes, and cut the Constraints bullet.
3. **LOW** — the `PATTERN-leaf-packages` constraint is plan-level and asserts nothing about the design.
   - Evidence: "`beamsetting` keeps its closed import set; the value check of `account` needs no new import" is a guess about the implementation.
   - Fix: cut it. The plan writer and the import guard enforce it anyway.
4. **LOW** — D1's last sentence repeats the `PATTERN-tolerant-records` constraint.
   - Evidence: D1 ends "The field is a known key of the tolerant entry record; an older build keeps it as an unknown key", and the constraint states the same rule.
   - Fix: cut the sentence from D1.
5. **LOW** — Scope "Out" repeats D10.
   - Evidence: the third Out bullet, "Moving an existing task worktree when its entry's value changes later…", restates D10 and D1's notice.
   - Fix: cut it from Scope.
6. **LOW** — D13's Rationale is provenance (creel #4300), and the support log's Turn 3 already records it.
   - Fix: write "operator decision", or cut the sentence and leave the trail in the support log.
7. **LOW** — D11's last sentence, "`lym board get` prints the entry's own field.", is no decision: `get` already prints every `Task` field.
   - Fix: cut it.
8. **MEDIUM (consistency)** — D12's glossary line nests backticks: an outer code span holds `` `default` ``, `` `&lt;n&gt;` `` and `` `auto` ``.
   - Effect: the record renders broken, and the citation check splits the span into odd tokens. A token like `~/.claude-account&lt;n&gt;` is exempt because of the `&lt;`, but the bare words are not.
   - Fix: put the glossary line in a fenced block, which no check reads, or drop the outer backticks.
9. **LOW** — Open risk 2 holds a consequence the writer already chose, so it asks the parent nothing.
   - Evidence: the risk is that a task moved between projects reads its settings from the new chain while it lands on its recorded parent. D2 already chooses this behaviour on purpose.
   - Fix: move it into D2 as a stated bound, or cut it. Open risk 1 does carry a real ask for the parent and should stay.

The completeness-before-leanness test held: no cut above drops a requirement the plan writer needs, because each one survives in the decision named beside it.

I made no further tool calls.
