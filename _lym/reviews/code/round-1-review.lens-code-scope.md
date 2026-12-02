```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal points of the decision record and report any untraced change or unbuilt goal point.

**Decisions** (the record's `## Goal`; it has no `Added after Discussion` entries):
- **G1** (`arbiter-orch-in-scope-race`): only one of the arbiter and the orch settles a stop. `circling continue` from either one is refused while the other holds the stop, and the refusal names the holder.
- **G2a** (`gate-fixer-overlaps-writer`, first "What to do" bullet): keep the expect-reply hold when the reply only acknowledges and promises a later message, *or* have the parent's instructions forbid such an interim reply.
- **G2b** (`gate-fixer-overlaps-writer`, second bullet): once the gate has started on a writer's output, hold that writer's mail until the gate and its fixer have finished, *or* stop the writer first.

**Changes → decisions:**
- **C1, settler admission.** Covers `settlerRefusal`, the `arbiterCaller` and `arbiterHold` deps and wiring, and the refusal way-forward constants in `internal/loomcli/circling.go`, plus the verb doc comment and help text. Traces to **G1**. Guarding `accept` as well as `continue` stays within G1, whose idea is "let only one of the arbiter and the orch settle a stop", and `accept` settles a stop too.
- **C2, `runArbiterStrand` extracted** in `internal/loomcli/decision.go` and reused by `newDecisionDeps`. Forced by C1, which needs the same arbiter-strand check.
- **C3, `internal/loomcli/doc.go` settler paragraph.** A doc made stale by C1, so forced.
- **C4, `circling_test.go` rows.** The tests for C1, so forced.
- **C5, gate hold.** Covers `internal/shuttleengine/gatehold.go`, the `gateHolds` check in `Runner.Send` (`run.go:1515`) and `Runner.SessionIdle` (`session.go:356`), and `beginGateHold`/`endGateHold` around the closure plus the leftover removal on `Wait` entry (`wait.go:304`, `wait.go:1931–1935`). Traces to **G2b**: the mail-hold option, with the fixer running inside the closure through `gatefixer.WrapRowGate` (`internal/loomcli/gatefixer.go:225`).
- **C6, `internal/shuttleengine/doc.go` hold paragraph and `TestGate_HoldsWriterInputWhileEntryRuns`.** The doc and test that C5 forces.
- **C7, `contracts/orchrole/orch-role.md:334–336`** ("record it first and reply after, and send no reply that only promises a later one"). Traces to **G2a**: the instructions option.
- **C8, `contracts/orchrole/orch-role.md:185–186`** (circling verbs refuse while the arbiter holds a stop). A role doc made stale by C1, so forced.
- **C9, comment-reflow commits `9e7eca0d3` and `3a7799ebf`.** Line breaks on comments this diff adds, so forced.

**Decisions → changes:**
- **G1:** built by C1, with C2–C4 and C8 forced by it.
- **G2a:** built by C7.
- **G2b:** built by C5, with C6 forced by it.

**Findings:** none. Every change traces to a goal point or is forced by one that does. Every goal point is built by at least one change. No commit carries a `Pattern-Departure:` trailer, and none is needed.

Tool calls: none. My inherited context held every file and symbol this lens needed.

Throwaway repositories created: none.
