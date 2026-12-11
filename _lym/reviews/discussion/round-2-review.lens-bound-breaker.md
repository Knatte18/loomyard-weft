```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked the record's bounds, guarantees and claims about existing code.

**Claims attacked**
- D1 / Constraints: `for-each-ref --contains` on a pre-12-01 `main` commit lists only `main`, `origin/HEAD` and `origin/main`. **Held.** The existing `set-aside/` tags share no history with `main`.
- D2: the fold is idempotent, and the folded prefix keeps its ids across squashes. **Held**, since author and committer now come from the source commit.
- D3: verification before any push. **Held.**
- D4 bound: "With the switch off, no code path rewrites the board branch". **Broken by omission (finding 4).**
- D4 / D8: the per-hub stamp, "the cache trim's stamp is per machine", and "a day writes at most one line per change of outcome". **Broken (finding 3).**
- D5 bound: "an unreachable host or a hub pause blocks no board write". **Held** for board writes. It is **broken** for the prime dobby tick that runs the verb (finding 5).
- D5: a local commit made between step 2 and step 5 is no loss. **Held.** It goes through the Bolt pusher's rejected push into `retryBoltPush` and then D6, or through the pull rule's D6.
- D5 bound: the lease, and only a tip whose tree equals the read tip's. **Held.**
- D6: "The three judges that meet the board branch's origin". **Held.** `replayBolt`'s only callers are `originreconcilemoves.go:291`, `runners.go:441` (the Bolt pull action) and `pushclassified.go:1089` (`retryBoltPush`). The `bolt.go:305` comment saying a coalesced push rebases the board matches nothing in `coalesce.go`.
- D6: the evidence chain for `TrackingValues`, `recordLandedPush` and the push entry. **Held** (`rewrite.go:43`, `push.go:431`, `pushdestination.go:147`).
- D6: the reflog exists because the stores are non-bare clones. **Held** (`logs/refs/remotes/origin/main` has 20,059 lines).
- D6 bound: a rollback to an older squashed tip is not realigned. **Held.**
- D6: a twin false-match on a repeated tree, message and date. **Held.** Even a false match is content-equal, so nothing is lost.
- D6 / D7: the 30-day `gc.reflogExpireUnreachable` bound. **Held.** The last-held entry becomes unreachable only at the fetch of the squash, which the pull that meets it follows at once.
- D7: "`refs/remotes/origin/HEAD` ... keeps its own reflog of its moves", pinned by `wc -l` printing 20036. **Broken (finding 2).**
- D7 versus PATTERN-fabric-boundary's stated reason why housekeeping is no destructive primitive. **Broken (finding 6).**
- Open risks: "A machine still on a lym without D6 meets the rewritten branch as a plain divergence and skips its Bolt pull". **Broken (finding 1).**

**Findings**

1. **MEDIUM, design** — `_lym/discussion/decision-record.md:253` (Open risks, third bullet)
   - The claim about an older lym is false.
   - First squash: the baseline is a new root commit, so `replayBolt`'s read of the merge base fails. Every Bolt pull, reconcile and push retry on that machine then returns an error, not a `diverged` skip. Its board writes through `PullThenCommitWritten` fail outright.
   - Later squashes: the folded prefix keeps its ids, so a merge base exists. Today's replay then re-applies every local commit after it, about a week of 8,000–10,000 commits, onto the new tip and pushes them back.
   - The operator's switch decision rests on this premise.
   - Evidence: `internal/gitrepo/ancestry.go:63-64` (`"have no common ancestor"` error); `internal/fabricengine/replay.go:590-592` (Bolt replay reads `MergeBase`); `internal/fabriccore/boltpull.go:94-114` (behind and ahead leads to `ActionRecordsReplay`, not a skip).

2. **LOW, consistency** — `_lym/discussion/decision-record.md:168-169` (D7)
   - `refs/remotes/origin/HEAD` keeps no reflog of its own. Its log file is 0 bytes.
   - `git reflog show refs/remotes/origin/HEAD` resolves the symref and prints `origin/main`'s reflog. A re-run printed 20062 lines for each.
   - So the pin proves nothing about origin/HEAD, and expiring it is redundant.
   - Evidence: `/home/knatte/Code/loomyard-LYMHUB/loomyard-weft/.git/logs/refs/remotes/origin/HEAD`, size 0; the `reflog show` counts match.

3. **MEDIUM, design** — `_lym/discussion/decision-record.md:82` and `:185-187` (D4, D8)
   - "the cache trim's stamp is per machine" is false. `CacheTrim` lives in the prime dobby's `State` record, under the prime worktree's `.lym/beam/`, which is the same place any new job stamp would live.
   - The record never names where the "per hub" stamp lives.
   - Counterexample: on a hub with no prime owner recorded, which D4 lets every machine's dobby try, each machine keeps its own stamp. Each then writes its own first line of the day and its own outcome changes. This breaks D8's bound "a day writes at most one line per change of outcome" and its "so the previous attempt is the hub's".
   - Evidence: `internal/dobbyengine/state.go:81-82`; `internal/dobbyengine/geometry.go:59-60`; `internal/dobbyengine/cachetrim.go:78-85`.

4. **MEDIUM, design** — `_lym/discussion/decision-record.md:85` and `:90-91` (D4)
   - The bound "With the switch off, no code path rewrites the board branch" holds only if the dobby is the verb's sole caller.
   - The switch check and the ownership check are placed in the dobby: the dobby test pins both, and the Constraint at line 232 says "The ownership check ... sit[s] in the dobby".
   - The fabric verb "which judges and acts" is not stated to check the switch itself, and the record never says whether it is reachable from a CLI or another caller.
   - Counterexample: any other caller of the verb force-pushes the board with the switch off, or from a machine that reads the root as owned elsewhere.
   - Evidence: `decision-record.md:85`, `:232`, `:280`.

5. **MEDIUM, design** — `_lym/discussion/decision-record.md:81` and `:111` (D4, D5)
   - D5 promises an unreachable host blocks no board write. But steps 1, 2 and 4 make git network calls: push, pull, fetch and the leased push.
   - Under PATTERN-pair-remote, `gitexec` waits out a host outage for up to 30 minutes.
   - D4 places the job "beside the cache trim" without saying it runs off the tick. The cache trim runs on its own goroutine so that a long run holds no tick.
   - Counterexample: run inline, a host outage stalls the prime dobby's whole tick — passes, landings, teardowns and starts — for up to 30 minutes, hourly.
   - Evidence: `internal/dobbyengine/cachetrim.go:60, 88-94` (goroutine); `internal/dobbyengine/loop.go:933` (tick order); `pattern/PATTERN-pair-remote.md:39-42`.

6. **MEDIUM, design** — `_lym/discussion/decision-record.md:163-167` (D7) and the `## PATTERN changes` section
   - PATTERN-fabric-boundary justifies housekeeping as "no destructive primitive" because "it deletes reflog entries only past git's own default expiry".
   - D7 adds `--expire-unreachable=now` in `housekeeping.go`, which breaks that justification.
   - The declared PATTERN change rewrites only the rule line. Neither it nor the review criterion at line 285 says the background's Store-housekeeping paragraph must change.
   - So the landed background would state a guarantee the code no longer keeps.
   - Evidence: `pattern/PATTERN-fabric-boundary.md:158-166`.

No throwaway repositories were created.

Tool calls:
1. `git reflog show` counts and the byte size of the origin/HEAD log file: to test D7's reflog premise, which my context held only as a bare 0-byte listing.
2. A grep for callers of `replayBolt`, `retryBoltPush` and `UpstreamFastForward`: to test D6's "three judges" claim one hop past the cited files.
3. A grep of `coalesce.go` for rebase: `bolt.go:305` says a coalesced push rebases the board, which would be a fourth path D6 does not name.
