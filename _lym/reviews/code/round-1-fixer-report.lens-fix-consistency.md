```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round-1 fix's change set. Read-only; no throwaway repositories created.

1. **MEDIUM**: `internal/dobbyengine/knockoff.go` `overrunWayForward` (F9), twin left unchanged.
   `contracts/orchrole/role-chases.md:17` still reads "A row past its usual time: read the run's agents, nudge the one at work through creel, and hold the run when it does not move."
   The chase line now says "nudge the one holding the row", and the stall opens only when no agent is mid-turn. The orch's contract therefore names an agent the stall rules out.

2. **LOW**: `internal/dobbyengine/doc.go`, "A failed read of that work, or a driver that reads dead, keeps the recorded row-overrun stall and opens none."
   "That work" includes "an agent mid-turn", but a failed session-state read does not keep the stall. `readSessionStatesByStrand` yields nil, no agent reads as mid-turn, and the stall can open.
   The F7 comment in `internal/battencli/wire.go` says exactly that ("no agent reads as mid-turn for the row-overrun stall"), so the two disagree. The `_lym/landing/summary.md` list (child, pause, driver, agents) is read the same way if "agents" is taken to cover session states.

3. **LOW**: `internal/dobbyengine/runnotice.go` `runNotices` doc, "keeps for the stall chase of the same tick each run found quiet or at work."
   It now also keeps the runs whose driver read dead (`unjudgedWork`), which the stall chase reads.

Tool calls:
- One grep over `.md`, `.go` and `.yaml` files for the changed phrases and symbols, to find twins outside the files already in context.
