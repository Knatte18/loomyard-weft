```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing the diff to the decisions that ask for it.

**Decisions.** The answer key is the decision record alone. Its `## Goal` has one Expected line offering two alternatives, and there are no `Added after Discussion` entries.

- **G1a:** a session whose process lives reads as idle and gets its mail.
- **G1b:** or a session read as dead makes `lym loom resume` start a fresh one.

**Changes to decisions**

| Change | Traces to |
|---|---|
| C1. `processLiveness` counts an entry of another PID namespace as doubt, through `writtenInOtherPIDNamespace` (`prober.go:40,57-60,78-82`) | G1a |
| C2. `registryEntry.PIDDomain` and its reworded type comment (`resume.go:30-38`) | Forced by C1, which reads the field; the prober already shared the type, so the old "resume check reads" wording was too narrow |
| C3. `proc.PIDNamespace` on Linux and Windows (`proc_linux.go:66-75`, `proc_windows.go:85-88`) | Forced by C1, its only production caller |
| C4. Package docs (`proc/doc.go:38-39`, `claudeengine/doc.go:504-505`) | Forced by C1 and C3 |
| C5. `TestProcessLiveness_PIDNamespace` (`prober_linux_test.go`) | Forced by C1, as its regression test |

No change traces to nothing. The range has no `Pattern-Departure:` trailer, and none is needed.

**Decisions to changes**

- **G1a is built by C1, with C2 to C5 in support.**
  - **Reads idle:** an unproven liveness settles nothing in `settle` (`sessionstate.go:291-312`), so the state comes from the turn signals. A writer waiting at its turn end without output then reads `idle-stalled`, cause `no-output`.
  - **Gets its mail:** `judgeReadiness` held the session only through its `SessionDead` case (`readiness.go:146-147`), and `idle-stalled` passes that switch. Creel's bell, inject and message lines go through `Runner.Send` (`creelengine/deliver.go:346,428,462`, `creelcli/delivery.go:149`), which uses that reading.
- **G1b is built by no change.** This is not a gap, because the goal joins the alternatives with "or" and G1a is built.

**Symptoms under Seen**

- **`dead`/`process-gone`, unread mail and no inject outcome:** covered by C1.
- **`lym tender revive` skipping the session:** it no longer skips it as dead. It still skips an idle session that did not stall on an API error (`tenderengine/resume.go`, `stalledOnAPIError`). That is revive's documented purpose, and the Expected line does not ask to change it.
- **`lym loom resume` answering "already running":** unchanged (`loomcli/resume.go`), and correct for a live session under G1a.

**Scope left out**

The unchanged resume-holder check (`checkResumable`, `sessionHolder`) is named as unchanged in the change description. The goal does not ask for it, so leaving it out is no scope gap. Whether it is correct belongs to the other lenses.

**Findings:** none.

**Tool calls**

1. Searched the creel packages for their send and state calls. My context had `Runner.Send`'s readiness gate but not whether creel's delivery goes through it, which the "gets its mail" half of G1a depends on.

I created no throwaway repositories.
