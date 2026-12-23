```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer proposals the fix carried out, by building cases where they go wrong.

**Challenged with no case found:** F1, F2, F5, F6, F7, F8, F9, F11, F13, F14, F15, F16, F17. For F12 I built only the case the record already states, a waiting task starting from the old dobby after 30 minutes.

**1. MEDIUM: D3, "The check also counts every action as waiting for every front task of the prime that is not done or abandoned" (F10)**
- **Summary:** the edge covers done actions too, so a legal and already met wait is refused.
- **Case:**
  - Action A is `done` and stays on the board for 7 days (D9). An agent files front task F with `depends_on: [A]`, or marks a task that already depends on A as front.
  - That wait is met, and A never starts again. The check still adds A→F beside F→A and refuses the write as a cycle.
  - The same happens through a task that the done action still lists in `holds`. D7 says a done action holds nothing, but neither edge is limited to open actions.
- **Evidence:**
  - `internal/boardengine/store.go:364-387` builds the adjacency over every stored entry, whatever its status.
  - It runs on each validated write of an entry, not only on a `depends_on` write.
  - D8's repair path files front tasks, so the refusal can hit an urgent repair.
- **Resolves it:** count both edges, the hold edge and the front edge, only for an action that is not `done`.

**2. LOW: D5, "It also wins over a stop mark", with D4's read before the write (F3)**
- **Summary:** a stop that lands between the runner's read of the mark and its write can lose to "not started", and the script then runs again.
- **Case:**
  - The runner sees a hub pause and reads no mark. The verb finds no outcome and writes its mark. The runner then writes "not started".
  - The dobby settles the action to the empty status with its stamps kept, so it starts again after the pause, although the caller stopped it.
- **Evidence:** the settling list in D5 gives "not started" the empty status, and the recorded outcome wins over the mark. A success or an exit code in the same window is a true outcome, so only "not started" is affected.
- **Resolves it:** let a stop mark win over "not started" when the dobby settles.

**3. LOW: D4, "On Windows the runner holds a named kill-on-close job … as `internal/shedverbs/loop.go` does", with D5's "nothing is left to end" and D10's end through that job (F4)**
- **Summary:** the cited model goes on without the job when it cannot be held, and the record gives no outcome for that.
- **Case:** `HoldNamedJob` fails and the runner goes on, as the model does.
  - `TerminateNamedJob` then finds no job and reports false, so the stop ends nothing. With a mark and a live runner the dobby settles "nothing yet" until the script ends or times out.
  - If the runner dies instead, the claim that its job closed with it is false.
- **Evidence:** `internal/shedverbs/loop.go:295-302` logs a warning and continues. `terminateNamedJobPlatform` in `internal/proc/namedjob_windows.go` returns `false, nil` when no such job exists.
- **Resolves it:** say that a runner that cannot hold its job ends as failed before it runs the script.

Throwaway repositories created: none.

Further tool calls:
- One `grep` for the callers of `findCycle`, `WaitEdges` and `Reaches`, with the surrounding lines of `internal/boardengine/store.go`. My context showed the cycle walk but not which writes and entries it covers.
