```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer applied as written (fix-proposal lens).

**MEDIUM — F5, `internal/loomcli/pawlwiring.go` `StartDobby` (now `orchcli.BeamUpWorktree(hub, landingDobbyWorktree(hub, slug))`)**
For a root-driven beam, a refused landing or an interrupted one now brings up the prime's orch, even though nothing stopped anything. The operator may have deliberately left that orch down, with `lym beam stop root` or after `lym adopt --no-orch`; a landing re-check that fails would start it again.
- Case: root-driven beam `b` under the prime. The prime's dobby is live and its orch was stopped on purpose.
- `landChecks` writes the dobby-stop marker (`beamawait.go:438`). `StopDobby` stays a no-op for a root-driven beam.
- The re-check fails, so `refuse` reads the marker as standing and calls `StartDobby` (`beamawait.go:470-471`). The `interrupted` path in `enter` (`beamawait.go:224`) does the same.
- `BeamUpWorktree` → `BeamUp(prime)` starts each part that is not live (docs/overview.md:959, "each part only when it is not live"), so the stopped orch comes back up.
- Before the fix this was a no-op. The review's proposal never weighed it, because it pairs a stop that stops nothing with a start that starts something.
- A sound alternative: for a root-driven beam, have `StartDobby` read the driving dobby's liveness first and bring nothing up while it is live. A start then happens only when the driver is down, which is the premise of F5.

**LOW — F4, a sibling left stale: `internal/adoptcli/archives.go:120-123`, `archiveSubject` doc**
The doc still says "the slug itself for `root` and a beam project, else the nearest beam project above it". The function returns `owners.AdoptSubject`, which now gives an open root-driven beam the subject above it.
- Before an adopt, `lym adopt --archives <root-driven beam>` passes `checkArchiveSubject`, since `IsProject && Beam` (`archives.go:110`).
- But `archiveSubject` groups that beam's own archived slug, and its members', under `root`, so the beam's listing comes back empty.
- After `lym adopt <beam>` the mark is cleared and the listing agrees again, so only the pre-adopt call and the doc disagree.

**Checked and holding:**
- **F4's other callers:** `validateRequest`'s task refusal (`adopt.go:249`) and the owned-elsewhere notices now name `root`, which is correct. `pairteardown.subjectRuns` (`endsubject.go:58`) now counts runs under a root-driven beam with root's processes, so they end when root moves. That is an improvement, not a breakage.
- **F1:** the owner check reads `Effective(parent)`, which for a root-driven parent is the driver's owner, so the check agrees with the adopt it names.
- **F2, F3, F6, F8, F9:** no case found where the proposal is wrong.
- **F10, F11, F12:** text only, consistent with the code they describe.

No throwaway repositories were created.

Tool calls:
1. grep of `AdoptSubject(` callers and `BeamUp`'s orch handling. My context held neither the full caller set nor BeamUp's body.
2. `adopt.go:238-262`, `archives.go:100-140`, `dobbyengine/owned.go:50-80`, `pairteardown/endsubject.go:45-70`, to see which callers key behaviour on the subject. None were in my context.
3. `pairteardown/endsubject.go:1-44` and the `subjectRuns`/`archiveSubject` call sites, to see what the grouping drives. Not in my context.
