```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal. Task: challenge the reviewer's F21 and F22 proposals as applied. Both were fixed as proposed, and I found no BLOCKING defect.

**1. MEDIUM — F21, `Record.Driver` set from the record's name (`06-strandbroker-rules.md` Record/`Decide`, `07-strandbroker-handler.md` step 2)**
- **Case:** a task strand starts a strand whose `Spec.Role` is `driver`, in its own pair worktree.
  - `agentname.Matches(full, "driver")` accepts any parsed name whose `Role == "driver"` (`internal/agentname/agentname.go:399-408`).
  - The card's refusal list rejects the `NameOverride` field. It does not reject `Role: "driver"`.
  - That strand's record then has `Driver` true and the caller as starter. A `loom-resume` of it passes `Decide`'s `Driver` test, and the run's real driver strand is never consulted.
- **Effect:** the caller can aim a typed resume line at a pane of its own choosing. Naming the driver by record name means a tent-chosen role can claim the driver slot.
- **Fix needed:** `Decide` should also require one `Driver`-true record in the target worktree, or refuse the role `driver` in a start spec.
- **Unchecked:** whether `ValidateRole` already rejects `driver`. I did not read it.

**2. LOW — F22, `refuseRestart` cited at the retry site (`08-loom-broker-runner.md`, `loom-driver` line)**
- The card says "as `lym loom start` does (`internal/loomcli/start.go:551`)".
- Line 551 is the retry inside `spawnOrAwaitPark`, after a park wait. The first-attempt call is `start.go:641`.
- The mirrored behaviour is correct, but the citation points at the retry site rather than the first check.

**3. LOW — F22, `refuseRestart` described as taking "the target run" (`08-loom-broker-runner.md`)**
- The signature is `refuseRestart(ctx, out, verb string)` (`internal/loomcli/ownercheck.go:109`). It takes no run argument.
- It judges the run that `c.arm` armed onto the CLI.
- The text "calls `c.refuseRestart` with the target run" implies a parameter that does not exist. It should say the run armed by `c.arm` is the one judged.

The call order for `loom-resume` matches `resume.go:340-353`: the refusal check comes first, then the bootstrap lock. I found no breakage there.

**Calls made (3):**
- Read `internal/loomengine/driver.go:15-45`, to confirm what `IsDriverStrand` accepts.
- Read `internal/loomcli/start.go:535-565` and `:630-650`, to see which `refuseRestart` site line 551 is.
- grep over `internal/loomcli` and `internal/agentname`, for the `refuseRestart` call sites and the `Matches` body.

No throwaway repositories were created.
