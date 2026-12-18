```yaml
lens: leanness
outcome: reported
```

Task: review the decision record and support log through the leanness lens, looking for content to move or cut.

- **MEDIUM**, Constraints, last bullet (stored tier 2 baselines on 2026-12-18): a snapshot that D7 makes obsolete. D7 takes the before figure from the baseline at each part's merge base, so these numbers go stale and are never read. Evidence: D7 says "The before figure is the package's stored baseline at the part's merge base". The bullet's own text admits a `git-lookups-in-process` landing moves them. Fix: move the figures to the support log, Turn 1. Keep only the fact that the tier 2 gate runs tiers 0 to 2 together, because the plan writer needs it to read the right row.
- **LOW**, D2 Rationale, "16 call sites across the repository, four of them behind one `internal/fabricengine` helper": this count goes stale and changes nothing in the decision. The support log already holds it. Fix: cut the count and say "built per test today".
- **LOW**, Open risks, second bullet (loomcli tasks): it repeats a guarantee D2 and D3 already have to make. It's a constraint that the change stays additive, not a risk. Fix: state it once as a bound in D2/D3 or in Constraints ("no existing field of `Shape` or `Registration` changes") and drop the risk line.
- **LOW**, Open risks, third bullet: it repeats D7's change-description clause word for word in effect. Fix: cut it.
- **LOW**, Auto-mode assumptions, first bullet ("every pick in the support log's question ledger is an auto-pick"): it points at a file the plan writer never reads, and the bullets after it already state the assumptions. Fix: cut it.
- **LOW**, Notes for the plan writer, third bullet ("The agents' counts of shapes per package are a start…"): it points at counts that appear only in the support log, which the plan writer never reads. As written it's empty for that reader. Fix: cut it, or give the one actionable part: read each test before you group it.
- **LOW**, D7 table, "pair builds in the study" column: it's justification, not a requirement. It passes the completeness test only because the Rationale cites it. Fine as is, but the target column alone would carry the decision.
- **LOW (emphasis)**, D2, "The closed shape set gains one shape… `CopyHub`": nobody counted this need, and the other D2 caller (fabricengine's helper) could use a registration instead. Fix: justify it with users who share it, per D4's two-copy floor, or drop it.

No content needs moving from the support log into the record. The record's decisions don't depend on narrative found only in the support log.

Further tool calls: none.
