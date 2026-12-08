```yaml
lens: fix-consistency
outcome: reported
```

Fix-consistency check: whether the changed text agrees with the sibling text, docs and role files it touches, and whether any twin was left unchanged.

**[MEDIUM] The orch role text says an `overridden` hand-on always follows the parent's call**

- **Changed text:** `contracts/orchrole/role-run-calls.md:56-57` ("the call ends the arbiter's attempt, and the run resumes with `lym loom resume` once the hand-on with cause `overridden` arrives"). The twin is `contracts/orchrole/role-chases.md:11-12` ("run `lym loom resume` once the hand-on with cause `overridden` arrives").
- **Problem:** both files tell the orch to wait for a hand-on with cause `overridden`. When the attempt concluded first, the verb now succeeds with `arbiter_concluded_first` instead (`internal/loomcli/circling.go:300-329`). No `overridden` hand-on ever comes, because the attempt's envelope was already saved with its own cause. The same holds for a failed end whose decision stands (`circlingWayArbiterUnended`): its hand-on carries the arbiter's own cause or `timeout`.
- **Consequence:** the role text names a trigger that does not arrive in those cases. A `timeout` or `died` hand-on is then treated as a fault under `role-run-calls.md:102-107`.
- **Evidence:**
  - `endArbiterAttemptAt` returns `concludedFirst` only when `settled && envelope.Cause != sheddriver.CauseOverridden`.
  - `circlingVerb` sets `result["arbiter_concluded_first"]` instead of `arbiter_attempt_ended`.
  - Neither role file mentions `arbiter_concluded_first`.
- **Possible change:** have both role files also cover a call whose envelope carries `arbiter_concluded_first`: the decision stands, so run `lym loom resume` without waiting.

Everything else agrees. The help text, `loomcli/doc.go`, the `shedarbiter/doc.go` overridden section, the `settleExisting` change, the summary's behaviour and Tests sections, and the fault cause list (which leaves `overridden` out) all match the code. A search for leftovers of the old refusal wording ("one settler", "verbs refuse you", "wait for the arbiter's verdict") found none outside a dated research note.

No throwaway repositories were created.

Tool calls:
1. Grepped the repository for leftovers of the old hold-refusal wording; my context did not cover files outside the changed set.
2. Grepped stencils, contracts and specs for hold or overridden wording, to find twins outside the changed files.
3. Read the arbiter lines of the shed driver stencil and grepped for consumers of the new cause and envelope key, to check no other reader needs the new key.
