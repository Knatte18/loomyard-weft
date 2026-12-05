```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the orch-park diff. I traced each changed function and branch with a concrete input.

**Functions and branches, the case run, and the result**

- **`checkParkChanges` with an empty strand name** (`park.go:58`, `taskguard.go:22`): `isOperatorOrOrchSession("")` returns true, so the operator still passes. Correct.
- **`checkParkChanges` with `ly:orch`**: `Parse` takes the two-part branch and gives role `orch`. `MatchesRole("orch","orch")` is true, so the orch passes. Correct.
- **`checkParkChanges` with `ly:orch-2`**: `MatchesRole` cuts `orch-`, the suffix is `"2"`, n=2 is at least 2, and `"2"` round-trips, so it passes. Correct.
  - With `ly:orch-1` and `ly:orch-02` the check is false, so both are refused. This is correct at the boundary.
- **`checkParkChanges` with `ly:area:orch`**: the three-part branch gives slug `area` and role `orch`, so it passes. Correct.
- **`checkParkChanges` with `ly:other:darn`, `ly:triage`, an intake strand (`ly:intake`) or a dobby strand**: the role is not orch, so the code goes on to the unchanged park-diff loop and refuses the change. Correct.
- **`checkParkChanges` with a strand name `Parse` rejects, such as `ly` or `a:b:c:d`**: `Parse` errors, so the function returns false and the write is refused. Before the diff this name was refused as well, being non-empty, so behaviour is unchanged. Correct.
- **An orch removing a parked entry that is not done**: this lifts the park, and the orch now passes. That matches "set and lift" in the entry. Correct.
- **An orch removing a parked entry that is done**: this passed before and still passes. Correct.
- **`checkParkedReleases` for an orch releasing `solo`** (`board.go:230`): the function takes no strand name, so the release is refused for every session. The diff changed only the message text, and it formats as before: `%s` subject, `%s` reason, `%s` `liftParkCommand`. A park the orch sets holds against the orch's own later release. Correct.
- **Guard order** (`board.go:212-231`): `checkParkChanges` runs before `checkParkedReleases`. So an orch write that lifts a park and releases in one upsert passes the park guard, and the release check then sees `after` with no park, so the write passes. This matches the operator's existing row "lifts a park and releases in one write". It is correct, and it is the intended way forward for a lift on the operator's word.
- **A refused write**: every check runs before `store.Save()` (`board.go:234`), so a refusal leaves the store unwritten. No state is left inconsistent. Correct.
- **`parkChangeRefusal` message**: the format arguments are unchanged (`strandName`, `slug`), and the string concatenation is well formed. Correct.

**Findings**

None in this lens.

In passing, outside this lens and for the affected-set lens to judge: three comments still describe the park guard as refusing agent sessions. They are the `Parked` field comment at `internal/boardengine/task.go:94` ("only the operator sets or clears it"), the comment at `internal/boardengine/store.go:594` ("refuses an agent session's change to it") and the comment at `internal/boardengine/runlock.go:226`. I did not judge them.

**Tool calls**

1. `internal/agentname/agentname.go` `Parse`, and a grep for the intake and dobby roles: my context had `MatchesRole` but not how a strand name splits into slug and role.
2. A grep for `parked` across `internal/boardengine` outside the test files: I needed the callers of the guards and the run-lock exemption for `Parked`.
3. `internal/boardengine/board.go:205-240`: I needed the order of the guards in the write critical section and that `Save` comes after them.

I created no throwaway repository.
