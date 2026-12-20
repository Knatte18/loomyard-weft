```yaml
lens: code-scope
outcome: reported
```

I reviewed the diff's trace to the decisions under the code-scope lens.

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries.
- **G1:** "Build the unlisted name through `orchroute.StrandOf`, so a beam bring-up acts on its own orch strand."
- **G2:** "pin the beam case in a test."

**Per change**
- **C1: `orchReceiver` takes an unlisted strand's name from the new `fixedOrchStrandName` seam.** It covers the `start.go` `orchReceiver` hunk, the removal of `orchStrandFullName`, and the `cli.go` seam field, import and `wireCLI` wiring to `orchroute.FixedStrandName`.
  - Traces to **G1**. It calls `FixedStrandName`, the fallback `StrandOf` itself uses (`internal/orchroute/walk.go:41`), not `StrandOf`.
- **C2: `harness_test.go` sets the seam to `"tst:orch"`.** Forced by C1: the synthetic location cannot reach `FixedStrandName`.
- **C3: the `TestStart_Refusals` row is rewritten to inject the seam's error.** Forced by C1. Whether it loosens the old row's assertions belongs to the handler, not this lens.
- **C4: `TestOrchInBeam` asserts the creel calls on `tst:b:orch`.** Traces to **G2**.
- **C5: `cmd/lym/filelength_test.go` lowers the ratchet entry for `start.go` from 1029 to 1017.** Forced by C1: the file shrank, and commit 82f2267 says it lowers the entry "to its current size".

**Per decision**
- **G1:** built by C1, with C2, C3 and C5 forced by it.
- **G2:** built by C4.

No change is unrequested scope, and no decision is left unbuilt.

**Findings**
1. **LOW, scope, `internal/orchcli/start.go:268` and `internal/orchcli/cli.go:332`.** The diff builds the unlisted name through `orchroute.FixedStrandName`, while the Idea names `orchroute.StrandOf`. Neither `_lym/landing/summary.md` nor a commit of the range says why it departs from the named route. `StrandOf` cannot stand in directly: it answers `""` with `recorded=false` when the orch state records no strand (`internal/orchroute/walk.go:31-33`). So the departure is likely sound, and fits the Seen's goal that the two lookups agree.
   - Evidence: `decision-record.md:13` (Idea); `internal/orchroute/walk.go:26-46`; the commit log of the range (3477a3b, 82f2267) carries no departure note.
   - Fix: one design-decision line in the summary naming why `FixedStrandName` replaces `StrandOf` for the unlisted case.

Tool calls: none; my inherited context held everything this lens needed.
Throwaway repositories created: none.
