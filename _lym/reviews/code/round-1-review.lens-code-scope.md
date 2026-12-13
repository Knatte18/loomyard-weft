```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change in the diff to the goal point that asks for it, and each goal point to the changes that build it.

**Decisions.** The record has only the `## Goal` and no `Added after Discussion` entries.
- **G0:** each site builds through `shuttleengines.Access` or refuses inside a tent, naming the host shell.
- **G1:** areacli `inside.go:271`, `lym area boot-session`.
- **G2:** loomcli `wiring.go:707/712` `wire`, and the armed verbs it serves, such as `loomPreRun`.
- **G3:** `orchcli.BeamUp` and `BeamDown` through `wireCLI`, with their callers in batten cancel, pawl wiring, beamcli and adopt.
- **G4:** tendercli `deps.go:422`.
- **G5:** pairteardown `cancel.go:272` and `reedsession.go:76`.
- **G6:** adoptcli `check.go:486`.
- **G7:** hubgeom `spawnorder.go:113`.
- **G8:** slackcli `wiring.go:206` through `creelcli.HubStrands`.
- **G9:** beamcli `hubstop.go:66` through `reedcli.DownReport`.
- **G10:** batten's arm in battencli `wire.go`.

**Changes and what they trace to:**
- **C1** `shuttleengines.InProcessReed`, its doc line and `TestInProcessReed` → G0, the builder the site changes share.
- **C2** areacli `bootSession` builds through `InProcessReed` → G1.
- **C3** `loomPreRun`'s tent refusal → G2. `wire` is unchanged. Its other in-process users are host-only or switch on the tent mark (`start.go:681`, `cli.go:312` step, `drivewiring.go:269`, `arbiter.go:237`, `looparm.go:187`).
- **C4** `wireHostCLI` and the `BeamUp`/`BeamDown` rewiring → G3. `BeamUpWorktree` goes through `BeamUp`, so it is covered too.
- **C5** tendercli `newShuttlePair` → G4.
- **C6** pairteardown `reedEngine` → G5. `cancel.go:272`'s runner takes the reed from `t.reedEngine` at `cancel.go:242`, so it is covered.
- **C7** adoptcli `primeReed` → G6.
- **C8** hubgeom `reviveWorktree` → G7.
- **C9** `creelcli.HubStrands` tent refusal → G8.
- **C10** reedcli `wireLocation` builds through `InProcessReed` → G9, by way of `DownWorktree`.
- **C11** battencli `taskReed`, its five call sites and the doc line → G10.
- **C12** the file-length ratchet entry lowered 1778→1772 → forced by C11. `wire.go` now counts 1772 lines, and PATTERN-file-length requires the entry to follow.
- **C13** doc.go edits in adoptcli, areacli, creelcli, hubgeom, loomcli, orchcli, pairteardown, reedcli, shuttleengines and tendercli → forced by C1–C11.
- **C14** `pattern/PATTERN-strand-broker.md` "Verbs with no request" bullet and its "Held by" line → forced: the refusing-verb rule went stale once new sites refuse. Whether the wording holds belongs to the affected-set lens.

No change traces to nothing.

**Goal points and the changes that build them:**
- G0 ← C1
- G1 ← C2
- G2 ← C3
- G3 ← C4
- G4 ← C5
- G5 ← C6
- G6 ← C7
- G7 ← C8
- G8 ← C9
- G9 ← C10, only in part (finding 1)
- G10 ← C11 and C12

**Findings**

1. MEDIUM, class `scope`, location `internal/beamcli/hubstop.go:89`.
   - **Summary:** G9 is only partly built. Inside a tent, `lym beam stop --all` does not refuse naming the host shell; it answers ok with a detached pid.
   - **Evidence:** `stopAll` (`hubstop.go:85-91`) runs `spawnDetachedStop` and returns `detachedStop{PID}` before any reed step. Only the detached child reaches `reedcli.DownWorktree`, which refuses in `wireLocation` (`internal/reedcli/cli.go:145`).
   - **Where the refusal goes:** `runHubStop` records it as one of its `Failures` and goes on (`hubstop.go:229-236`). The child prints its envelope to nil stdout (`hubstop.go:118` comment).
   - **The claim it contradicts:** the change description's "so `reedcli.DownWorktree` and `lym beam stop --all` refuse".
   - **Fix:** add a tent check in `stopAll` before `spawnDetachedStop` that returns `shuttleengine.NoBrokerRequest("lym beam stop --all reaches reed's tmux server")`.

Tool calls:
1. Read `loomcli/arbiter.go` 220-245, `drivewiring.go` 260-280, `brokerrun.go` 320-345 and `start.go` 675-690 to confirm that loom `wire`'s in-process runner and reed users other than run's pre-run either switch on the tent mark or are host-only. The manifest had only their grep lines.

No throwaway repositories created.
