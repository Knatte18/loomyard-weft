```yaml
lens: fix-way-forward
outcome: reported
```

I checked the ways forward the fix added to the decision record, through the fix-way-forward lens.

**MEDIUM: one reflection whose starter's dobby is down blocks reflection on the whole machine**
- **Changed text:** D4 says: "A dobby whose worktree is not the one the record names never stops, extends or clears that reflection while that worktree exists: it skips the step for the tick and releases the lock." It also says: "the record alone keeps a hub to at most one reflection in flight per machine."
- **Problem:** the only way forward is the starter's own dobby. When that dobby stays down and its worktree stays, for example a beam whose dobby was stopped, nothing settles the reflection. Every other dobby skips it on every tick, and since a record is in flight, no new reflection starts. Notes from every run pile up in the hub directory with no bound.
- **Evidence:** Open risks covers only "A machine whose dobbies are all down", not one stalled starter blocking dobbies that are running. The deadline does not help here, because only the starter acts on it.
- **Possible fix:** let any dobby clear the record and keep every note once the deadline plus some margin has passed.

**LOW: a record with no strand is cleared without stopping its agent**
- **Changed text:** D4 says: "A record that names no strand, left by a crash between the start and the strand's write, settles the same way: its report settles it, its passed deadline clears it, and otherwise it waits."
- **Problem:** with no GUID, the settle cannot read the agent's usage-limit waits, so it uses the bare deadline. An agent that started before the crash and is waiting at a usage limit can outlive that deadline. The settle then clears the record without stopping the agent, since no strand is named. Once the backoff passes, a second agent can start while the first still runs. That contradicts the record-first order's goal that "no second agent starts".
- **Evidence:** for a record with no strand, D4 names no way to find or stop that agent.

I made no further tool calls and created no throwaway repositories.
