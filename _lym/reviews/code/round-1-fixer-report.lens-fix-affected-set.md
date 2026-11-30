```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covers every member of each set-premise finding (fix-affected-set).

**Findings left unchecked:** F7, F8, F9 and F11 have no set premise, so I reran no search for them. No set-premise finding was skipped: F5 and F4 by new search; F1, F2, F3, F6, F10, F12 and F13 from context.

**1. MEDIUM: F1's "memory outlives a failed read" does not hold for three failed reads.**
Changed text: `internal/dobbyengine/doc.go` ("The memory outlives a pause, a cancel under way and a failed read") and the `_lym/landing/summary.md` design bullet ("outlives … a failed read, so one halt or stall is posted once").
- **Run records unreadable:** `internal/battencli/dobbyreads.go:255-259` leaves the run out of the tick. `recordOwed` (`passes.go`, `delete(s.Runs, slug)`) then drops its whole entry, `Severe` included. On the next good read, an operator halt is posted and mentioned again, and a stall is chased again. The cleanup the fixer removed from `severeHalts` was redundant with this, so the wipe predates the fix and was not closed.
- **Respawn memory unreadable:** `internal/battencli/dobbynotice.go:108-112` reads the child as not capped. `readRunStall` takes its `default` branch and drops the driver stall and its post. The next good read opens a new `driver-<row>-<now>` key, with a second chase and, under `full`, a second severe post.
- **Child lock unreadable:** `childDriverLockHeld` (`dobbynotice.go`) reads "alive" without an error, so `readRunStall` ends the driver stall the same way.

Either fix those paths or narrow the two sentences to the reads that do keep the memory.

**2. LOW: the role text is stale or ambiguous for the new stall behaviour** (`contracts/orchrole/role-autonomy.md`).
- Under Severe halts, the orch relays "each `[operator] severe halt` line the dobby sends you for a stall", which now includes question stalls. Under Full autonomy, "An agent's question: answer it yourself … and never relay it". With the button off under `full`, the two conflict.
- Chases still says "A hold ends the chase". A stall not yet chased when the hold lifts is now chased one interval after the lift.

**3. LOW: F6/F1 coverage is missing two members** (`internal/dobbyengine/severe_test.go`).
- F6's "a failed Slack post … retried" is pinned only for the operator-halt post. No row fails the stall post's `seams.Slack` in `chaseStall`, though `slackFails` could.
- F1's new "a cancel under way keeps the memory" branch in `severeHalts` has no row. No test sets `CancelMarker` on a severe-harness run.

Outside this lens: orch-role's "Only these reach you" still omits other dobby `Notice` lines (push summary, orphan pair, describer). Those omissions predate this change.

Tool calls beyond context:
- Grep for `deps.Notice(` sites in `internal/dobbyengine`: my context did not show the full set of lines the dobby sends (F5).
- Grep for the stall-kind wording and `halt_chase_min` across `internal`, `contracts`, `docs` and `_lym/landing`, plus orch-role's notice lines: my context could not show that no other two-kind description remained (F4).
