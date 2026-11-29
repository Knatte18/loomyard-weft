```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I mapped the diff's changes to the goal points of the board entry under `## Goal`.

**Decisions.** The record has no `Added after Discussion` entries.
- **G1:** `carriesOverInert` returns false when the call is Finalize's gate, which also covers the landing queue's batch gate.
  - Built by C3.
- **G2:** keep the call's gate key that `openGreen` already takes on the green run, and compare it there.
  - Built by C2, with the named key from C1.
- **G3:** check first which key names Finalize's gate in every run kind.
  - Built: the change description's design decisions record the check, and the bound is stated in C4.
  - I verified the claim: no Finalize row in `contracts/recipes/*.yaml` sets `gate_key`.
  - The landing queue's batch gate takes the leader's `deps.GateKey` (`internal/landingshed/finalize_batch.go:303`, `verifygate.go:158`) through `gateCallSource`, and so the `--gate finalize` call.
- **G4:** `gate.gates.&lt;key&gt;.reuse: false` is no substitute.
  - Honoured: the diff does not use it, and the `noReuse` path is unchanged (`green.go:349`).

**Changes and what each traces to.**
- **C1:** the `gateslot.FinalizeGateKey` constant, and `goReadGates` using it (`internal/gateslot/tiers.go:140-142`, `:174`).
  - Forced by C2, which compares against the key; PATTERN-code-conventions asks for one named constant.
- **C2:** the `greenRun.exactTreeOnly` field, set in `openGreen` from `gate == gateslot.FinalizeGateKey` (`internal/gatecli/green.go:310-312`, `:350-353`), plus the doc line on `openGreen` (`:332`).
  - Traces to G2.
- **C3:** the `g.exactTreeOnly` guard and doc lines in `carriesOverInert` (`green.go:469-472`).
  - Traces to G1.
- **C4:** three new lines in the `# Inert paths` section of `internal/gatecli/doc.go`.
  - Forced by C3: the package doc describes the carry.
- **C5:** the held-tests carry test moves from `--gate finalize` to `--gate parent-align` (`scopes_integration_test.go:1174-1178`).
  - Forced by C3: the old row asserted a finalize carry that C3 removes.
- **C6:** a new `TestGateTest_Scopes` row, "a finalize run reruns over inert-only history and carries only a pass of its own tree".
  - Forced by C3: it is that change's test.
- **C7:** commit `c1c3f28cc`, which rebreaks the comments added by the diff at sentence ends.
  - Forced by C2, C3 and C4: it edits only comments those changes added.

**Findings:** none. Every change traces to a decision or is forced by one, and every decision is built.

Outside this lens, for the correctness lens and the handler:
- An entry that `recordInertCarried` writes for the current tree during a call of another key, such as `parent-align`, is a whole entry on the exact tree.
- A later `--gate finalize` call on that tree takes it through `covered` (`green.go:420-423`), so Finalize would still stand on a pass no run took on that tree.
- That is the outcome the Seen section rules out ("reuse a pass only on the exact tree").

Tool calls:
1. An awk over `contracts/recipes/*.yaml` for `gate_key` inside Finalize rows, to verify G3. The earlier greps in my context matched `gate_key` and Finalize separately, not inside one row.
