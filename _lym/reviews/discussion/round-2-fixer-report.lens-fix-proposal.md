```yaml
lens: fix-proposal
outcome: reported
```

Task: test each reviewer proposal the fixer carried out (F18 and F19) by building cases where the proposal itself is wrong.

**MEDIUM — D3, the changed bullet that begins "When creel settles the module's forward unanswered after its chases"**

The rule settles the original only when creel's chases settle the forward. Creel also settles a forward unanswered when the orch that read it is gone, and in that case the original stays open with no limit.

The case:
1. The orch reads the module's forward, then its strand ends, for example through a restart or a stop.
2. Creel settles the forward unanswered with the reason `holder-gone`. The creelengine package doc (gone-holder paragraph) says: "A read message that expects a reply and has none is settled unanswered with the reason `holder-gone`."
3. The module receives the same `CREEL` sender notice as for a chase settle. The Reply discipline section says any message settled unanswered sends that notice to a program that has read.
4. The changed text only acts on a settle that comes "after its chases", so the module does nothing.
5. The module marks the original every tick, so the creel sweep never moves it.
6. Under D3's change to `isOpenQuestion`, the asker's turn end stays held until the asker is removed. This is the same failure F18 raised, reached by another path.

Fix: make the module settle the original on any unanswered settle of its forward, whatever the reason. Change the acceptance bullet the same way, or add a `holder-gone` row to it.

The F19 proposal (a prune list kept in the dobby's state record, filled when the dobby counts a landing) held up under the cases I built:
- `clearDoneRuns` waits for the count.
- Nothing is counted while a tidy agent is in flight, and the clear waits then too.
- The first read baselines its landings without counting them, as the changed text says.

Further tool calls: none. Throwaway repositories created: none.
