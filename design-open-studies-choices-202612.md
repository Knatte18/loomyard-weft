# Say yes or no to what eight old studies propose

`open-studies-choices-202612` · Note · user, docs · done

Eight of the ten oldest open studies under `docs/research/` still wait for a yes or no.
Answer the orch per number, such as "1 no, 2 no, 3 keep Opus".
The orch then has each report's `status` and `outcome` set, and closes this note.

1. **Ideas from tree-sitter-analyzer** (`quarry/tsa-quarry-2026-10-24/report.md`).
   Four ideas are not built: a `lym quarry enclose` verb, a list of changed symbols in review prompts, a verb that lists a symbol's callers for the plan writer, and a test that finds dead file and symbol names in the docs.
   - **Choice:** build any of them, or decline all.
   - **Recommendation:** build only the list of changed symbols, after a check on past reviews that it shows defects the reviewers missed. Decline the rest: the plan check already finds missed callers, and the monthly docs check now reads the docs against changed code.

2. **What the Claude review fan misses that Codex finds** (`codex/review/claude-review-gaps-2026-10-27/report.md`).
   It proposes six texts for the plan reviewers. Three were tried on Codex and showed no measurable gain, and a check of each card against every other has since landed (`1ae03e17f`). Two are untried: a wider search for everything that reads a changed name, and a table of new exports and tests per card.
   - **Choice:** try the last two, or decline.
   - **Recommendation:** decline.

3. **What the darn writer spends on** (`loom/darn-writer-anatomy-2026-11-08/report.md`).
   A Sonnet writer cost about $1.40 less per run than Opus on changes of the same size, with quality not measured. The `docs` and `driver` profiles already write on Sonnet; code still runs on Opus. A Sonnet writer with an Opus advisor was later benched and declined.
   - **Choice:** keep Opus for code, or bench Sonnet 5.6 or a lower effort against it.
   - **Recommendation:** keep Opus and close the study.

4. **Codex as the darn writer** (`codex/darn-writer/codex-darn-writer-bench-neve-2026-11-17/report.md`).
   In one small task Codex made the same fix as the landed one, in about 13 minutes against 6. Its dollar cost is unknown, since lym has no Codex prices.
   - **Choice:** approve Codex as a darn writer, or not yet.
   - **Recommendation:** not yet. One small task is too little; decide it with the note `codex-engine-parity`, which already holds the missing prices.

5. **Gemini CLI or Antigravity as a third engine** (`engines/gemini-antigravity-engine-study-2026-11-17.md`).
   Neither fits: Google is moving individuals off Gemini CLI, and Antigravity's terms do not support being driven by a tool like lym on a consumer plan. The build is estimated at 12 to 20 tasks.
   - **Choice:** decline, or look into an API-key or enterprise account.
   - **Recommendation:** decline.

6. **Codex as an extra code reviewer** (`codex/review/assist-verdict-2026-11-18/report.md`).
   Over 14 rounds it found 14 real defects no Claude reviewer had, and 2 false ones. The study proposes to keep it on every darn on Neve. No archived run has used it since 2026-11-23, and it is off in the config.
   - **Choice:** turn it on again, or leave it off.
   - **Recommendation:** leave it off. The study in point 7 later measured that it adds about 3 minutes per run.

7. **What makes Code-Review slow** (`code-review-cost-per-input.md`).
   The added time was the wait for that extra Codex reviewer. The study proposes to skip it on small changes, to write more of the review before the wait, and to stop its session at once when it is done.
   - **Choice:** follows point 6.
   - **Recommendation:** decline if the reviewer stays off. If it is turned on, make these three changes first.

8. **Claude usage that tokencount does not count** (`tokens/usage-outside-runs-2026-11-18/report.md`).
   `tools/tokencount` missed 22.5 % of the usage over about two weeks: mostly motif and raddle runs, and the orch when the tool runs from a task worktree.
   - **Choice:** make it count them, or leave it.
   - **Recommendation:** leave it. Run it from the prime, where it counts the orch, and use a separate study when the whole spend matters, as on 2026-12-02.
