```yaml
lens: interactions
outcome: reported
```

Task: interactions lens. I checked each pair of the record's decisions that act on the same state, and each acceptance criterion and constraint against the decisions it touches.

**Pairs checked**
- D2 × D3 (grouping rule vs rebuild, folded ids stable across squashes): held. Committer and author are taken from the source commit.
- D2 × D6 (trailer and effective day vs twin and folded-day verdict): held. The baseline folds every day up to its own, and the day is read from the chain ending at the tip.
- D3 × D5 (verify before the leased push): held.
- D3 × D5 step 5 / D6 (the ref the fast-import stream writes vs realign only through D6's mover under its locks): broken, F-I3.
- D3 × D7 (refs left by the rebuild vs reflog expiry): held only if the stream's ref holds the new history; D3 does not say which ref, see F-I3.
- D4 × D5 (retry cadence vs abort on diverged Bolt or lease refusal): held.
- D4 pause skip × D5 step 1 pause gate and network waits: broken, F-I2.
- D4 switch-off bound × D6 (realign runs whatever the switch says): held. D6 fires only on a rewrite, and its rollback/foreign-rewrite bound covers the rest.
- D4 × Added after Discussion entry (when the daily run fires): broken, F-I4.
- D4 per-hub stamp × D8 "previous attempt is the hub's" × D4 no-owner bound: broken, F-I1.
- D5 × D6 (rewriter finds T through the full reflog read past its own push entry for S): held.
- D5 steps 1–4 lock-free × D6 mover locks: held. Only step 5 takes the board write lock and the push lock.
- D5 step 2 × concurrent board commits (D8's and other dobby event appends start the board pusher): held. The lease refuses, or D6 replays the commit.
- D6 × D7 (expiry after realign vs the entry the next squash's D6 read needs): held. The current tip's entry stays, and later fetches fast-forward.
- D6 replay × D7 set-aside bound: held.
- D7 × housekeeping's gc: held, stated in Constraints and Open risks.
- D8 × D5 (line written after the verb returns, carrying old and new tips): held.
- D1 × D9: held.
- AC D2 table vs D2: held.
- AC D6 table vs D6: held, the squasher's own realign row included.
- AC flow test vs D1/D3/D5/D6/D7: held. The second clone's replay has no conflict, so no set-aside tag pins the old history.
- AC dobby test vs D4/D8: broken, the Added entry's trigger and D4's hourly cap are not pinned (F-I4).
- Constraints (fabric-core, fabric-boundary, ownership in the dobby) vs D2/D4/D6/D8: held.

**Findings**

**F-I1 — MEDIUM, consistency, `_lym/discussion/decision-record.md:82` (D4) and `:183-187` (D8)**
- Summary: D4 says "The job keeps its own stamp per hub; the cache trim's stamp is per machine", and D8 relies on that stamp: "so the previous attempt is the hub's". Neither says where a hub-wide stamp lives.
- Evidence: the cache trim's stamp is `State.CacheTrim` in the prime worktree's `.lym/beam/` State record (`internal/dobbyengine/state.go:81-82`, `internal/dobbyengine/geometry.go:59-60`, `internal/dobbyengine/cachetrim.go:78-85`). That record is per hub on one machine, so the contrast D4 draws is false.
- Consequence: on a hub with no prime owner, which D4 lets every machine's dobby try, each machine keeps its own stamp. D8's bound, at most one line per change of outcome per day, then holds per machine, not per hub.
- Fix: name where the stamp lives. Either D8's bound says "per machine", or the stamp goes in a store every machine shares.

**F-I2 — MEDIUM, design, `_lym/discussion/decision-record.md:81-85` (D4) × `:100-114` (D5)**
- Summary: D4 checks for a hub pause only before the attempt and does not say the verb runs off the dobby's tick.
- Evidence: D5 step 1's `Bolt.Pull` waits at `pauserecord.Admit` (`internal/fabricengine/bolt.go:268`). `Admit` waits at the gate while a pause stands (`internal/pauserecord/hold.go:466-475`). Steps 1, 2 and 4 also make network calls that wait out host outages.
- Consequence: a pause that starts after D4's check, or a host outage, holds the prime dobby's whole tick, with runs, landings and teardowns stuck behind it. The cache trim D4 sits beside runs on a goroutine for exactly this reason (`internal/dobbyengine/cachetrim.go:60-61,91`).
- Fix: D4 states that the attempt runs off the tick, as the cache trim does, and that at most one attempt is in flight.

**F-I3 — LOW, design, `_lym/discussion/decision-record.md:63-66` (D3) × `:109` (D5 step 5) and `:149` (D6 mover)**
- Summary: D3 writes the rebuild "in one `git fast-import` stream" but does not name the ref the stream updates.
- Why it matters: a fast-import `commit` command must name a ref, and fast-import moves that ref when the stream ends. If the plan points it at the board branch, the local branch moves to the unverified new tip before the push. That bypasses D6's mover, its locks and its re-judge, which D5 step 5 relies on to place a commit made between step 2 and step 5.
- Fix: D3 names a scratch ref outside the board branch, and says the verb deletes it after the push or after an abort.
- Evidence: D3's text at record lines 63-66 against D5 line 109 and D6 line 149. The tool fact rests on git-fast-import(1); I did not probe it.

**F-I4 — MEDIUM, consistency, `_lym/discussion/decision-record.md:81` (D4) × `:201-203` (Added after Discussion) × `:277-283` (dobby acceptance criterion)**
- Summary: the operator's entry fixes the trigger at "the dobby's first action on a new day". D4 still says only "daily work of its own, beside the cache trim".
- Evidence: the cache trim is due 24 hours after its last start (`internal/dobbyengine/cachetrim.go:50-56`), not at a day boundary. D4 does not say whether "new day" means a UTC day; D2's "today" is UTC.
- Gap in the criteria: the dobby test pins neither the first-action trigger nor D4's "at most once an hour" retry.
- Fix: D4 cites the Added entry and fixes the day boundary as UTC, to match D2. The dobby criterion gets the first-tick-of-a-new-UTC-day trigger and the hourly cap.

Outside my lens, noted only: D7's premise that `refs/remotes/origin/HEAD` "keeps its own reflog of its moves" is false. In the live store, `logs/refs/remotes/origin/HEAD` is 0 bytes; `reflog show` resolved the symref to `origin/main`'s reflog.

**Tool calls**
1. Read `pauserecord.Admit` in `internal/pauserecord/hold.go`: my context showed the call in `Bolt.Pull` but not whether it waits or refuses during a pause.

I created no throwaway repository.
