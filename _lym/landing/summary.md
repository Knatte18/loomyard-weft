# Record the decisions on eight open research studies

Eight reports under `docs/research/` still stood at `status: open`, though each now has a decision.
This change sets `status` and `outcome` in each report's header, and the matching outcome line in `docs/research/README.md`.

| Report | Status | Decision |
| --- | --- | --- |
| `tsa-quarry-2026-10-24` | declined | The plan check already finds missed callers, and a monthly job reads the docs against changed code. The list of changed symbols in review prompts is excepted and first tested against past reviews. |
| `claude-review-gaps-2026-10-27` | acted-on | The card-against-card check landed, three texts showed no measurable gain, and the last two are declined. |
| `darn-writer-anatomy-2026-11-08` | acted-on | Opus stays the writer for code; the `docs` and `driver` profiles write on Sonnet. |
| `codex-darn-writer-bench-neve-2026-11-17` | declined | One small task is too little to approve Codex as a darn writer. |
| `gemini-antigravity-engine-study-2026-11-17` | declined | Neither product fits being driven on a consumer plan. |
| `assist-verdict-2026-11-18` | declined | The extra Codex reviewer stays off, since Codex is disabled. |
| `code-review-cost-per-input` | declined | That reviewer is off; the report's three changes come first if it is turned on. |
| `usage-outside-runs-2026-11-18` | declined | `tools/tokencount` stays as it is. |

To check by hand: the outcome of `claude-review-gaps-2026-10-27` does not say which numbered proposals are the last two.
Proposals 1, 2 and 4 are the ones without gain, and proposal 5 is the one that asks for a comparison across cards,
so the two declined texts are read most naturally as proposals 3 and 6.

## Merge danger

**Door:** two-way
**Blast radius:** docs
