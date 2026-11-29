---
round: 1
focus:
  - "In `contracts/stencils/darn/darn-fragment-make-change-gated.md` step 1, the writer runs the named test through `--tier <its tier>` for whatever tier the failure names. Settle whether this holds for every tier, `tier3` included, against `pattern/PATTERN-test-speed.md` (`No gate runs tier3`), `pattern/PATTERN-test-stand-ins.md` (a run asks its parent for a `tier3` run) and what `internal/gatecli` refuses a run agent."
  - "Read steps 1 to 3 of the gated fragment whole, as a writer would. Settle whether the new run and its exceptions agree with the rest of Step 4 (the rules for no gate, subagents, the single measuring run and gate measurements) and with `darn-template-write.md`, and whether the instruction covers each outcome of the run."
  - "Settle whether the changed doc comments in `contracts/stencils/stencils.go` and `internal/darnengine/spec.go`, the fragment's header comment, and any other repository doc describing the darn writer's gate runs or parent asks all match the new behavior."
  - "Check the changed line in `internal/loomcli/wiring_darn_test.go` and the constants in `internal/darnengine/spec_test.go`. Settle whether the ungated cases' absence assertion became looser than at the review base, whether the `Loosened-Check:` trailer on the range names a measured cause for it, and whether the new assertions pin what their comment states."
---

Seed focus for round 1, set from the decision record and the diff of the review range.
