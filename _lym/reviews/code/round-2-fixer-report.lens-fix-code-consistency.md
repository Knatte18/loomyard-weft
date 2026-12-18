```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the change set agrees with its surroundings and covers each finding's whole set (fix-code-consistency).

Sets left unchecked:
- F1: I did not list every network call the dobby loop now makes through the new gate.
- F14 and F9: checked. F14's one other `CommandContext` site on a run path, `shedverbs/loopchild.go`, was already named by the review.

**1. BLOCKING: the new gate also holds the dobby's own loop**

- **Changed text:** `internal/beamcli/cli.go`, the `tendercli.InstallNetworkGate(...)` call in `deps.Locked`, and the Open risks line in `summary.md`, "it holds the dobby's own network calls too".
- **What is wrong:** The loop was never gated before, because the dobby starts in the hub root. It is written to keep ticking during a pause and to check pauses itself.
- **How it stalls:**
  - `tick` runs `d.catchUp` synchronously (`dobbyengine/catchupwait.go`, `CatchUp(d.deps.CatchUp)`) and `d.pushSummary` before `drivePasses`, `moduleTick` and `deps.Tick`.
  - The prime's `deps.Tick` carries the hibernate request and ticks its programs (`beamcli/dobbydeps.go:594`).
  - `pauserecord.Network` waits on `context.Background()`, so the first network call under a hub pause parks the whole loop until the pause is lifted.
- **What stops meanwhile:** notices, run watch, triage, intake, the hibernate carrier and the binary re-exec. SIGTERM does not end the wait either.
- **A likely way to hit it:** a hibernate without resume-on-wake leaves the hub paused, and the wake owes a catch-up (`docs/overview.md`, the hibernate bullet: "otherwise the hub stays paused until `lym tender resume` or `lym hibernate cancel` lifts it").
- **Not verified:** which catch-up and push-summary calls actually reach the network on a quiet hub.
- **Still unanswered:** the review marked this exact question as unverified in F1's `fix`. The fix applied option (b) without answering it, and the summary states only the holding, not the stall.

Calls made:
1. Grep of docs, pattern files and package docs for gate wording, because I had not seen what they say about the gate.
2. Grep for runproc role readers and bootstrap-child mentions, because the new role's consumers were not all in context.
3. Read the `remoteteardown.go` and `pusher.go` exemption sites and the carrier wiring lines, to see whether process-wide exemptions run inside the dobby.
4. Read `tendercli/doc.go` and `tenderengine/processes.go`, and grepped `docs/overview.md`, for twins that depend on the gate or role.
5. Read `docs/overview.md` around the pause and hibernate text, grepped for signalling sites and read the hibernate exemption seam, none of which was in context.
6. Grep of the hibernate carrier, the tick hook and the catch-up call, to learn whether they run synchronously in the loop.
