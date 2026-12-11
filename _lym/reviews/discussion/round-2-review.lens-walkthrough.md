```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough. I ran each decision's mechanism end to end on one concrete case.

**Walkthrough list**
- **D1** — case: today's store, with `main` holding the board, `main-weft` disjoint from it, and the existing `set-aside/` tags sharing no history with `main`. Only the board branch and its tracking refs reach the folded commits. Purpose met.
- **D2** — case A: a first run turns everything before 12-04 into one baseline, and the next day folds day 12-04 into one group on top of the baseline, whose id is kept. Purpose met. Case B: one board commit F, written on 2026-12-11 by a machine whose clock read 2027-06-01. Purpose **not met**, see W1.
- **D3** — case: the stream rebuilds a baseline and then about 9,000 kept commits. The verification inputs are what the stream produces. The ref the stream writes is never named, see W2. The purpose is met only if a ref outside the board branch is used.
- **D4** — case: the first dobby tick of a UTC day on the prime, with the switch on and the root not owned elsewhere. The verb returns lease-refused, and the job tries again an hour later. Purpose met; the per-hub stamp is covered by other reviewers.
- **D5** — case: Bolt at T with nothing owed. Step 1 pulls, step 2 reads T on both sides, step 4 pushes S leased on T, and `recordLandedPush` writes an `update by push` entry at S (`internal/gitrepo/push.go:431`, `internal/gitrepo/pushdestination.go:147`). Step 5 hands D6 a local head at T. Purpose met.
- **D6** — case A: the squashing machine. Newest-first reflog values are [S (push), T (fetch), …], so the last-held tip is T, whose twin is S, and the move is made. Purpose met. Case B: a second machine M2 with head H = T2 + C, where T2 is three days old and M2 fetched T3 without pulling. The newest value H descends from is T2, its twin is kept in S's chain, and C is replayed with T2 as base. Purpose met.
- **D7** — case: the two-repository store after a realign. The board branch, the tracking ref and `worktrees/_bolt/logs/HEAD` are expired. The `refs/remotes/origin/HEAD` step acts on a reflog file that is empty on disk, see W3. Purpose met: the step adds nothing and harms nothing.
- **D8** — case: hourly lease refusals, then a squash. Lines are written for "lease refused" and "squashed", and none for the repeats. Purpose met; the stamp's home is covered by other reviewers.
- **D9** — case: the run files one note. Purpose met.

**Findings**

**W1 — MEDIUM, design, `_lym/discussion/decision-record.md:43-46` (D2's effective-day bullet)**
- **Summary:** capping a future-dated commit's effective day at today never lets that day fall before the cutoff. So F and every commit after it never fold until real time passes F's committer date plus seven days. This breaks D2's claim that "a commit dated in the future holds nothing back".
- **Walk:**
  - Run on 2026-12-25: F's raised day is 2027-06-01, capped to 12-25. The cutoff is 12-18, so F stays.
  - Every later commit is raised to F's effective day of 12-25, so none of them fold.
  - The next day the cap moves to 12-26, and the same happens again. The rule is stateless (built "from the board branch's first-parent chain and the time now", line 40), so this repeats every day until 2027-06-08.
- **Why the test misses it:** the D2 acceptance row "one dated in the future" (line 260) checks a single run, so it passes and hides this.
- **Fix:** derive the effective day from the newest commit backwards. Each commit's day is the minimum of its own UTC day and its successor's effective day, and the newest commit is capped at today. Days stay monotone, a future-dated commit takes its successor's day, and it folds on schedule. The D2 row should run the rule on a later day and check that F folds.
- **Evidence:** `_lym/discussion/decision-record.md:42-47`, `:260`.

**W2 — LOW, design, `_lym/discussion/decision-record.md:66` (D3)**
- **Summary:** D3 never names the ref its fast-import stream writes, but every `commit &lt;ref&gt;` command in a fast-import stream names a ref, which fast-import moves when the stream ends.
- **Walk:** if that ref is the board branch, step 3 moves the local branch to S before the push and outside the movers' locks. That bypasses D5 step 5's "realigns its own Bolt through D6". fast-import also refuses that non-fast-forward update unless it is given `--force`.
- **Fix:** D3 names a scratch ref outside `refs/heads/` that the stream writes and the verb deletes after the push or an abort.
- **Evidence:** `_lym/discussion/decision-record.md:63-67`, `:109`.

**W3 — LOW, consistency, `_lym/discussion/decision-record.md:168-169` (D7)**
- **Summary:** D7's premise that `refs/remotes/origin/HEAD` "keeps its own reflog of its moves" with 20036 entries is a misread.
- **Evidence:** the live store's `.git/logs/refs/remotes/origin/HEAD` is 0 bytes (`ls -la` of `loomyard-weft/.git/logs/refs/remotes/origin/`, read in the handler's context). `refs/remotes/origin/HEAD` is a symref to `refs/remotes/origin/main`, so the `reflog show | wc -l` figure is git resolving the symref and printing origin/main's reflog.
- **Effect:** expiring origin/HEAD acts on an empty file. The sentence and its pin are false, though the step does no harm.
- **Fix:** replace the sentence with the observed fact: origin/HEAD is a symref with an empty reflog of its own. Drop it from the expiry list, or keep it with that reason.

I made no tool calls and created no throwaway repositories.
