```yaml
lens: guard-reach
outcome: reported
```

Guard-reach review of the plan's guards, refusals and branches.

No guard is unreachable, and I found no guarded site that recurs on an unguarded path. These guards are reachable:
- **Card 5 step 1:** a push error or pull skip ends the attempt as `BoltSquashFailed`.
- **Card 5 step 2:** local tip ≠ upstream is reachable through a board commit made between the pull and the fetch.
- **Card 5 step 3:** a `CheckSquashedChain` error is a fail-loud guard.
- **Card 5 step 4:** the lease refusal is reached by the test hook.
- **Card 5 step 5:** a pull error after the push is reachable.
- **Card 4:**
  - Expiry runs only where `realignBolt` runs. `replayBoardCheckout` calls `realignBolt` only when `action.Base != ""` (internal/fabricengine/runners.go:444). The other two callers pass a non-empty base.
  - A detached HEAD and a ref the store lacks are both reachable. The tracking ref is `refs/remotes/origin/<branch>` in both layouts (internal/fabricengine/clone.go:818), as the card says.
- **Card 7:**
  - The switch, owner and pause gates are reachable. `PauseCovers("")` is covered only by a hub-scope entry (internal/pauserecord/record.go:155).
  - The in-flight, `DoneDay`, hourly-retry, empty-outcome and changed-outcome branches are all reachable.

Findings:

1. LOW — Card 3 (`Repo.ImportChain`), the identity guard. The error for a name or email holding `<`, `>` or a newline cannot be reached from the only input, a chain that `FirstParentChain` read from git-made commits: git strips those characters from identities when it writes a commit. Evidence: card 3 Intent bullet 4. The input comes from `fabricengine#firstParentChain` → `gitrepo#Repo.FirstParentChain`. Fix: write it as a fail-loud invariant guard and name no reaching input.

2. LOW — Cards 2 and 5 against the landed realign verdict (D2, D6). On a first squash, if the board was quiet for more than seven days and the read tip's committer date is earlier than its predecessor's, the squashing machine's own realign misses its folded day:
   - Card 2 gives the baseline commit the committer date of its group's `Last`.
   - In the new chain the baseline is the root, so its effective day is that raw date's day. That day can fall before the read tip's effective day, which `EffectiveDays` raised to the predecessor's day.
   - `ChainFoldsDay` folds a day under a baseline only when `days[i] >= day` (internal/fabriccore/boltsquashday.go `ChainFoldsDay`, baseline case). So `Folded` is false, there is no twin, and `RealignVerdict` keeps the Bolt (internal/fabriccore/boltrealign.go `RealignVerdict`).
   - The Bolt then stays at `BoltSkipDiverged`. Card 5 step 5 returns that as an error with the outcome `BoltSquashed`.
   - The next day, step 1's pull skips as diverged, so the job fails every hour until someone steps in.
   
   No data is lost. Fix: have card 2's check, or card 5, refuse to push when the read tip is folded and the rebuilt baseline's effective day is earlier than the tip's. Alternatively, name this case in card 5's Intent and bound it.

3. LOW — Card 5 against D4's pause bound. Card 7 checks the hub pause only when an attempt starts. Steps 2 to 4 (fetch, import, leased push) do not pass the pause gate; only `Bolt.Pull` does, through `pauserecord.Admit` (internal/fabricengine/bolt.go `Bolt.Pull`). So a hub pause taken after the attempt starts still lets the force-push through. Evidence: card 7, "A due attempt then needs … no hub pause", checked before the start is recorded; card 5 steps 2 to 4. Fix: check the pause again in card 5 before step 4, or state in card 7 that the check is made once, at the start.

Tool calls:
- Read internal/fabricengine/runners.go:425-455 and pauserecord `covers`/`Covering`: whether every `realignBolt` call carries a base, and what `PauseCovers("")` matches. My context showed only the call-site line numbers.
- Grepped fabriccore `RecordsNamespaceOf` and fabriclayout `RecordsNamespaceRoot`: the one-repository records namespace, for card 4's tracking ref. Not in my context.
- Grepped `refs/remotes/origin` refspec writers: the one-repository fetch refspec's destination (clone.go:818), for card 4's tracking-ref claim. Not in my context.
