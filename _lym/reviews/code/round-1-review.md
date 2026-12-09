---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: docs/research/tokens/spend-2026-12-02/spend.py:520
    summary: Fork transcripts write a third of the week's cache-write tokens at the one-hour lifetime, but the report says every message used the five-minute lifetime, and the fork-miss and re-write costs are priced at the five-minute rate, so change 4's saving is understated and the five changes are ranked wrong.
    fix: "In spend.py, price each excess write at the message's own lifetime split, not at p[1]. At line 520-523 replace `p = PRICES[f['model']]` and `c['$excess'] += f['u']['cw'] * (p[1] - p[3]) / 1e6` with `c['$excess'] += price_parts(f['model'], f['u'])['cw'] - f['u']['cw'] * PRICES[f['model']][3] / 1e6`. At line 430-431 replace the `extra` formula with `extra = rewrite / m['u']['cw'] * price_parts(m['model'], m['u'])['cw'] - rewrite * PRICES[m['model']][3] / 1e6` (rewrite is never above m['u']['cw'], and the branch is reached only when rewrite >= 20,000, so the divisor is never zero). Make the Totals block print the window's one-hour cache-write tokens (sum of u['cw1h'] over priced messages) beside the total cache-write tokens. Re-run `python3 -I spend.py` and update report.md from its output: delete the sentence `Every message requested the five-minute cache lifetime.` (line 57) and state instead that fork transcripts write at the one-hour lifetime and main sessions at five minutes, with the printed token totals; in section 5 rewrite line 297-298 to name both multipliers (a one-hour write is 40 times a cache read on Opus and 20 times on Sonnet); update the fork-miss table (lines 319-327), the re-write table (lines 337-344), the lede bullets at lines 32-33, section 8's rank 4 row and its rank order (lines 439-445), and the matching bullets in _lym/landing/summary.md (lines 15, 18 and 22-25). An independent replay of the fork first messages, approximate and not checked against spend.py's thread logic, put the fork-miss excess at about $564 (10.1%) rather than $344.77, which would rank change 4 above the darn writer move ($451); take the figures from the script's output, not from this estimate."
  - id: F2
    severity: MEDIUM
    class: design
    location: docs/research/tokens/spend-2026-12-02/spend.py:206
    summary: Compactions are counted over each whole transcript file, outside the window included, and once per copy of a transcript held in two config directories, so the report's compaction figures (239 in hub orchs, 102 for the ~/.claude orch "in three days", 26 for the account1 orch) are wrong.
    fix: "In read_file (spend.py:206), count a compact summary only when `lo <= when.date() <= hi` (when is already computed at line 203) and only once per entry uuid across all transcripts: pass a set of seen compaction uuids into read_file from main() and skip an entry whose e.get('uuid') is already in it. Re-run the script and update report.md lines 352-353 (compaction counts by kind), the compactions column of the ten-sessions table (lines 366-367), and line 381, whose `compact 102 times in three days` rests on 102 compactions dated 2026-11-15 to 2026-12-04, only 24 of them on a 2026-12-02 to 2026-12-08 UTC date by a direct count of that transcript's isCompactSummary lines. Two ly:orch transcripts, one under ~/.claude and one under ~/.claude-account1, both start their compactions at 2026-11-15T12:41:11Z, so they are copies of one session and the uuid check is needed beside the window check."
  - id: F3
    severity: MEDIUM
    class: design
    location: docs/research/tokens/spend-2026-12-02/spend.py:648
    summary: The filter meant to keep only runs whose first message falls in the window is a no-op, since `start` is taken from in-window messages only, so the before-first-edit figures of section 7 include runs that began before 2026-12-02 and the report's claim that they do not is false.
    fix: "In read_file, record each session's earliest assistant timestamp before the window check at line 223 (for example `session.first_seen = when if session.first_seen is None else min(session.first_seen, when)`, with `self.first_seen = None` in Session.__init__), and at line 647-648 compute `start = min(s.first_seen for s in ss if s.first_seen)` and skip the run when `start.date() < lo`. Re-run the script and update section 7's paragraph (report.md lines 428-432: the run count, $2.28, $1.84, 19.4%, $11.74 and the Discussion count), the lede bullet at line 36, and the 9.6 sessions per run at line 426. In the lede at line 36 say `a writer run` rather than `A darn run`, since the set includes weaver and webster runs (WRITER_ROLES, spend.py:57)."
  - id: F4
    severity: LOW
    class: consistency
    location: docs/research/tokens/spend-2026-12-02/report.md:357
    summary: "\"Code-Review reviewers have the most, 126\" is false by count: the script's restarts line gives the Code-Review bouncer 135 restarts against the reviewers' 126; the reviewers lead only by cost ($12.95)."
    fix: "Replace `Code-Review reviewers have the most, 126.` with `Code-Review reviewers cost the most, $12.95 over 126 restarts; the bouncer has the most restarts, 135.`"
  - id: F5
    severity: LOW
    class: consistency
    location: docs/research/tokens/spend-2026-12-02/report.md:221
    summary: "\"Every other role runs at medium\" is contradicted by the script's high-effort table: Sonnet discussion-burler-review ($2.67), the hub agent temp ($1.67), sampler ($1.54), pr-reviewer ($0.90) and the hub-level arbiter ($0.38) also run at high."
    fix: "Add `pr-reviewer`, `sampler`, some Sonnet `discussion-burler-review` seats, the hub agent `temp` and the hub-level arbiter to the list at lines 218-220, or replace line 221 with `Every other role runs at medium, bar a few under $3 each.`"
  - id: F6
    severity: LOW
    class: design
    location: docs/research/tokens/spend-2026-12-02/report.md:271
    summary: "\"Sonnet at half of Opus's\" price is untrue for cache reads, which both list at $0.20 per million (spend.py:36 and :39), and cache reads are 30.8% of the dollars; that is why Opus to Sonnet saves only about 40% of a role's cost while the sentence implies half."
    fix: "Replace `and Sonnet at half of Opus's.` with `and Sonnet at half of Opus's on input, writes and output but the same $0.20 on cache reads, so an Opus role with mostly cached prompts saves well under half.`"
  - id: F7
    severity: LOW
    class: consistency
    location: docs/research/tokens/spend-2026-12-02/report.md:44
    summary: The method says spend.py produces every table, but the sampled Code-Review fan table (lines 309-313, its 95,014, 9,766, 92,076 and 99,711 figures) comes from no output of the script.
    fix: "Change line 44 to `spend.py beside this report produces every table but the sampled fan in section 5:` and, before the table at line 309, state that it is read by hand from the transcripts of one Code-Review session, naming that session's title and date so a reader can find it."
  - id: F8
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:18
    summary: The change description puts $178.28 on idle gaps past the five-minute lifetime, but $178.28 is all cache re-writes; the report's own table puts the within-five-minute re-writes in it too, and the idle-gap rows the script prints sum to about $150.
    fix: "Replace the bullet with `- Cache re-writes within a thread cost $178.28 in all, about $150 of it after idle gaps past the five-minute lifetime, mostly in the hub orch.`, taking both figures from the re-run spend.py output once F1 is fixed."
---

The diff adds a study (`report.md`), the script that produces it (`spend.py`) and one index line.
I ran `python3 -I spend.py` on this machine: it finishes in 17 s and reproduces the report's tables to the cent,
covering all three config directories and the 2026-12-02 to 2026-12-08 window in local dates.
Prices match `internal/shuttleengine/claudeengine/pricing.go` row for row, Haiku 5.5's long-prompt card included,
and `price()` splits five-minute and one-hour writes correctly, so the week's total of $5,594.76 is sound.
The shares in sections 1 and 2 add up, and the hub-agent, hub-orch and fork sums check.
The rank 5 estimate is right: $730.91 × 13.8k / 29.1k / 2 ≈ $173.
Every study question in the board entry has a section, the prices are stated as an API-list-price equivalent,
and no code outside the study's directory changes.
The README entry matches its neighbours, and its `by:` value follows the index's own definition of that field, so it is no tooling-name finding.

### [BLOCKING] One-hour fork cache writes are priced as five-minute writes, and the report denies they exist

**Location:** docs/research/tokens/spend-2026-12-02/spend.py:520

**Issue:** Report line 57 says every message requested the five-minute cache lifetime.
A deduplicated count over the window's transcripts finds 154.2M of 535.3M cache-write tokens at the one-hour lifetime, across 14,295 messages, every one in a `subagents/` fork transcript.
`price()` charges these correctly, so the total stands.
But the fork-miss excess (spend.py:520-523) and the re-write excess (spend.py:430-431) price every write at `p[1]`, the five-minute rate,
while a one-hour write costs 1.6 times as much.
The forks that miss are the ones writing at one hour, so the $344.77 behind change 4 is understated;
an approximate independent replay gives about $564, enough to move change 4 above change 3.
Section 5's explanation of the 43.2% (line 297-298) rests on the five-minute multiplier alone.
The mixed lifetimes also bear on line 316's open question of why the first fork misses, since the forks request a different lifetime from their parent.

### [MEDIUM] Compaction counts ignore the window and count copied transcripts twice

**Location:** docs/research/tokens/spend-2026-12-02/spend.py:206

**Issue:** The `isCompactSummary` count runs before any window check, over the whole file.
The `~/.claude` loomyard orch transcript holds 102 compactions dated 2026-11-15 to 2026-12-04, 24 of them in the window, so "102 times in three days" (line 381) is wrong.
The account1 orch's count moved from the report's 26 to 27 between the report's run and mine, from a compaction on 2026-12-09.
Two `ly:orch` transcripts in different config directories share a compaction history, so the hub-orch total of 239 counts one session twice.

### [MEDIUM] The run start filter of section 7 never excludes a run

**Location:** docs/research/tokens/spend-2026-12-02/spend.py:648

**Issue:** `ms` holds only priced, in-window messages, so `start.date() < lo` is always false.
Runs that began before 2026-12-02 enter the before-first-edit mean with only their in-window spend and an in-window first edit,
contradicting "whose first message falls in the window" at report line 428.
The script's own comment at line 571 makes the same unkept promise for the per-run table, though section 3's text does not repeat it.

### [LOW] The restart leader is misnamed

**Location:** docs/research/tokens/spend-2026-12-02/report.md:357

**Issue:** By count, the bouncer's 135 restarts exceed the reviewers' 126.

### [LOW] Several roles besides those listed run at high effort

**Location:** docs/research/tokens/spend-2026-12-02/report.md:221

**Issue:** The script's "High effort by role and model" table lists five roles the paragraph leaves out.

### [LOW] Sonnet is not half of Opus on cache reads

**Location:** docs/research/tokens/spend-2026-12-02/report.md:271

**Issue:** Both models list cache reads at $0.20 per million, so the halving claim misleads exactly where most tokens go.

### [LOW] One table is not produced by the script the method names

**Location:** docs/research/tokens/spend-2026-12-02/report.md:44

**Issue:** The sampled-fan table at lines 309-313 cannot be traced to spend.py's output or to a named transcript.

### [LOW] The change description's idle-gap figure is the whole re-write total

**Location:** _lym/landing/summary.md:18

**Issue:** $178.28 includes the within-five-minute rows of the report's re-write table; the idle-gap rows alone are about $150.

## Rejected

- The comparison in section 3 of $4,502 over 397 runs against $4,909 over 398 worktrees names its window and landed-run differences and claims no agreement, so it is no finding.
- The board entry's Method names `lym report cost`, `timing` and `convergence` for run attribution; the report attributes runs by session title and quotes `lym report cost`. Every study question is answered, so the unused verbs are no scope gap.
- The five savings overlap (the model moves and the fork-miss fix touch the same reviewer and fixer spend), but the report ranks them one by one and never sums them.
- Lym, darn, the orch and the rows are the report's own subject in this repository, so naming them is not a tooling-name finding.
