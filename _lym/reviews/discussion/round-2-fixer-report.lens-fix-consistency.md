```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency: checked whether the sections around the round-2 changes still agree with them, and looked for a change made in one place whose twin elsewhere was left as it was.

- LOW — the added entries "Accounts are registered per hub" and "Every session shows the account line" in `_lym/discussion/decision-record.md` still use the old key name, while every decision now uses `claude.registered_accounts`.
  Evidence: the first entry's Decision reads "in its claude.accounts on the machine layer". The second entry's Rationale reads "a hub that registers no accounts ... a hub with no claude.accounts shows nothing". The record's rule for folding added entries is to rewrite the record so it carries the call, so a reader sees two names for one key.
- LOW — D6's Rationale is now stale against D6's own changed sentence and D5's new re-pick.
  Evidence: D6's Rationale reads "an `auto` orch moves only at a usage limit, as a task worktree does". After the F2 change, an `auto` row also moves at launch when the hub drops its account. The same staleness is in support-log Q4, "an `auto` row keeps its account".

Everything else the changes touch agrees with them:
- Scope, D1, D5, D8 and D10 all use the new key name.
- Constraints bullets 2 and 4, the Auto-mode D4 assumption, Open risks, and the D4, D5, D6 and D9 criteria all agree.
- In the support log, Q5, Q11 and the Round 2 entry agree.
- D8's "at a launch" pick also covers the new launch re-pick.

Further tool calls: none.
