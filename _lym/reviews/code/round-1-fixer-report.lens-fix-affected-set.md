```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning the searches behind the set-shaped findings (F1, F2, F6) against the change set.

Findings left unchecked: none.

no findings

- F1 (every capped call): `runFront` is reached only from `cli.go` (test) and `cardverify.go`. Both go through `front.run`, which records the wait after `startOrJoin` for started and joined runs.
- F2 (fixer sessions): the card fixer rig, loom and hub Webster runners are wired. The fixer `Await` gets the exclusion through `WaitReader` on the runner.
- F6 (wiring sites): each of the three `SetGateWaits` sites has an assertion.

Outside this fix's scope: the tackler, intake, dobby, arbiter and answerer deadlines still leave out only usage-limit waits. I did not check whether those sessions run gate calls.

Tool calls, none of which created a throwaway repository:
- grep for callers of the front functions: the context showed `cardverify.go` nowhere.
- grep for `NewRunner` and `SetGateWaits` sites: the full runner set was not in context.
- grep for usage-limit wait readers and docs mentions: other deadline sites were not in context (output truncated).
- read of `looparm.go` around its runner, plus a `wiring.go` grep: needed to see what the unwired loom runner does (it only stops steps).
- grep for the caller context of `looparm.go`'s runner: the function name was not in the previous slice.
- grep for timeout-exclusion wording: needed to find stale sibling statements.
