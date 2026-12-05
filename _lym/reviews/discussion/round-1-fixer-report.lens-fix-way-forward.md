```yaml
lens: fix-way-forward
outcome: reported
```

Lens: fix-way-forward. I checked that each refusal, next step, row and test the fix added can be reached and leads to progress.

**Findings**

1. **MEDIUM.** The new row in the D4/D5 acceptance bullet can't be reached by the test that bullet names.
   - Changed text: "a decision-class BLOCKING finding at the cap is ruled in scope and reaches the fixer in the granted round".
   - The bullet names "one broad driver-rule test … Tier 0", but the ruling in scope is made by the arbiter session running `lym loom circling continue --in-scope`, and the cause check sits in `internal/shedadapters/circling.go:119`. A driver-rule test exercises the driver's drive decision. It runs neither the arbiter nor the circling verb, so it can't observe a decision-class finding being admitted in scope at a `hard-cap` cause and reaching the fixer.
   - Evidence: `driverules.go:300-303` shows the driver only routes to the arbiter. `circling.go:101,119` shows the in-scope check lives in shedadapters.
   - Way forward: move the in-scope half to a Tier 0 shedadapters circling test, where `--in-scope` on a `hard-cap` escalation is admitted with a grant and refused without one. Put the arbiter half in the D3 arbiter test or a Review bullet on the arbiter stencil. The driver-rule test keeps only the routing to the arbiter.

2. **LOW.** D9's guard bound, rewritten in full, still doesn't say the admitted darn task may be created queued, which is what releasing it means.
   - Changed text: "The guard admits a new task only with recipe `darn`, made from notes of its batch, and with no `run_settings`, project, lane, order, front or priority", next to the unchanged "and any project, profile or queue change".
   - A release is a write that leaves a new task queued with an empty status (`boardengine/queue.go:96-99`), and that write enters the task into its parent's release queue. Read against "refuses … any queue change", the agent's release, which D9 requires ("make and release a darn task"), could be refused.
   - Way forward: state that the guard admits the darn task with an empty status, so the write releases it, and that "queue change" means moving tasks already in the queue.

Everything else the fix added has a reachable state and a way forward that makes progress: the failed-append notice posts, a failed flush post is retried next tick, a D3 ruling that rests on an outside action hands on as today, a second transient halt or a package over budget twice is handed back, and the Tier 0 labels match the dobbyengine and boardengine tests.

I created no throwaway repository.

Calls made:
- grep of the dobbyengine tests that mention intake, plus their tier lines and the boardengine release functions: to check the D9 dobby test can run at Tier 0 and to find what a release is. My context had neither.
- `sed` of `boardengine/queue.go:70-115`: to read the release rule (`stampReleases`/`releases`), which my context lacked.
