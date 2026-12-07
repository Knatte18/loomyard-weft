```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the decisions that ask for it.

**Decisions.** The answer key is the decision record alone. Its `## Goal` holds the board entry, and the record has no `Added after Discussion` entries.
- **G1**: close the gap for the stops still handed to a piecer (driver, arbiter, gate, verify and unsettled). The piecer should read the agent's reply without reading the creel journal. The entry allows either way: (a) bring those stalls under nudgeFirst, or (b) give the piecer's nudge verb (`ActionPiecerNudge`) a bounded wait that reads the reply and prints it.
- **G2**: the quiet run notice is already partly covered, and its episode reaches a piecer through its stall. It is "the rest of the gap" only through G1's piecer nudge, so it asks for no separate change.

**Changes, and the decision each traces to.**
- **C1**: in `internal/dobbyengine/piecer.go`, the nudge verb's wording becomes `lym creel post --wait-reply --timeout %[3]s <agent> "<text>"`. `startPiecer` sets `nudgeWait` to half of `beam.piecer_timeout_min` and passes it as the third format argument; the `piecerVerb` doc comment is updated to match. This traces to G1, option (b): a bounded wait that prints the reply or says none came.
- **C2**: `PiecerPrompt` now reads the stencil with `stencilstore.ReadForEngine` and its doc comment says so. The stencil gains the line "Run `nudge` in the foreground {{template "engine-foreground-timeout"}}", and its header comment notes the engine block. This is forced by C1: a waiting verb run in the foreground needs the engine's long tool timeout, or the tool would cut the wait short.
- **C3**: the stencil's reading bullet now asks the agent through `nudge` when the piecer holds that verb, and falls back to `lym creel log` otherwise. It keeps the rule "nudge it again only for something new". This is forced by C1: the old "read `lym creel log` for the reply" instruction became stale for a piecer whose nudge prints the reply.
- **C4**: in `internal/dobbyengine/doc.go`, the piecer section gains a bullet on the nudge verb's wait. This is forced by C1, since the package doc describes the piecer's behaviour.
- **C5**: in `internal/dobbyengine/piecer_test.go`, `TestPiecer_RunNotice` asserts the waiting post with `5m0s` and the Claude foreground-timeout phrase. This is forced by C1 and C2.

**Decisions, and the changes that build each.**
- **G1**: built by C1, with C2–C5 supporting it.
- **G2**: no change is needed. The entry calls it partly covered, and its remaining reach to a piecer goes through G1's verb, which C1 covers for every stop a piecer takes, the stall after an unheeded notice included.

**Findings:** none. Every change traces to G1 or is forced by C1. No decision is left unbuilt, and the commit carries no `Pattern-Departure:` trailer that would need judging.

**Tool calls:** none. My context already held the decision record, both diff pieces and the commit message.

**Throwaway repositories:** none created.
