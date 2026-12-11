```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed, with no tool calls made.

**Findings**

1. **MEDIUM**: card 5 steps 2 and 7, and card 2's `BoltSquashFacts` ("the owed push, the pull, ... the closing pull").
   - **Summary:** The fix turns the owed push and both pulls into snapshot "field reads". They mutate state, and `runRule` can read a field again.
   - **Evidence:** `snapshotReader` has `reread` (snapshotread.go:159) and `readFields(..., again bool)`, and `runRule` re-reads on transport failures (executor.go:46 onward). A field reader that runs `b.PushRecorded` or `b.Pull` can run twice on a transport failure.
   - **Evidence, continued:** `boltPullRead` keeps its fetch in a read but replays inside an action (`ActionRecordsReplay`).
   - **Breakage:** A rerun of the closing pull or the owed push is not idempotent in the effects it records (`rec`, `Losses`), and no card states a once-only guard. The proposal also places "the closing pull" in a read although it follows a landed push.

2. **MEDIUM**: card 5 step 5's `ErrBoltSquashBaselineSkew` way forward ("a later day's attempt folds past the skewed commit, so no action is needed unless it repeats"). Card 2's baseline-refusal paragraph and the review's own premise say the same.
   - **Summary:** The claim that the skew clears once the cutoff moves is false for a quiet board.
   - **Evidence:** The baseline group's `Last` is the last commit before the cutoff. A later cutoff does not change `Last` unless a newer commit crosses it. A skewed `Last` with nothing after it is refused on every attempt, and the dobby retries hourly each day (card 7).
   - **Evidence, continued:** The retries are not an error loop; each attempt just fails again. The text tells the operator to wait, but no action ever clears it until a new commit ages past the cutoff.
   - **Breakage:** The squash is silently stuck, and the event record shows the same line on each new day.

3. **LOW**: card 5 step 6 and the Intent's "appends `fabriclayout.KindRemoteBranchUpdated` ... naming the board ref and the new tip".
   - **Summary:** The kind's documented meaning does not cover this use.
   - **Evidence:** fabriclayout/mutation.go:33 says it "records a leased push once it observably moved a task branch on the remote". The board ref is not a task branch, and no card edits that comment.

4. **LOW**: card 2 `BoltSquashFacts` and card 5 steps 5 to 6. The fix lists no edit to `Produced` or `Action`.
   - **Summary:** The import and push actions need data the plan does not say how to carry.
   - **Evidence:** `ActionBoltSquashImport` needs the chain to write, the `Kept` prefix tip, the new tip and the read tip. `registeredRunner` takes `(env, action)` and returns `Produced`.
   - **Evidence, continued:** Card 2's Edit group names only `Snapshot`. Card 5 says the runner "takes `SquashedChain`", which needs the plan. That plan is rule state, not an `Action` field.
   - **Breakage:** Whoever writes the cards must invent new fields on `Action` and `Produced` that no card lists. `validate-plan` cannot catch that.

5. **LOW**: F8 as proposed (skip switches return `BoltSquashFailed`).
   - **Summary:** With the skip env set for a hub, the prime dobby attempts and fails every hour all day.
   - **Evidence:** Card 7 leaves the day open for any outcome but squashed and nothing to fold, and logs one dobby line per attempt. The day's first failed attempt also records an event.
   - **Breakage:** Deliberately held pushes (`SkipPush`) now log hourly failures and one failure event a day. No card gates the retry on the switch.

**Calls made**

None. All lines cited above come from files already in context, except fabriclayout/mutation.go:33, which came from an earlier grep shown in context.

No throwaway repositories created.
