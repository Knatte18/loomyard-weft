```yaml
lens: code-affected-set
outcome: reported
```

Task: run the code-affected-set lens. For each change in the diff, find what reads or describes it, and report anything the diff left wrong.

**Per change, the set found:**

1. **Step 4 item 1 of the gated fragment: the writer now runs the reported failure's test itself through `--tier <its tier>`.**
   - Fragment header comment (lines 1–4): covered.
   - `DarnFragmentMakeChangeGated` doc in `contracts/stencils/stencils.go:61-64`: covered.
   - `DarnInputs.GateFixed` and `DarnTable` docs in `internal/darnengine/spec.go:74-75` and `:92-94`: covered.
   - The darn package doc (`internal/darnengine/doc.go`) and `docs/overview.md` never described the ask: nothing to change.
   - The Claude and Codex `darn-subagents.md` engine blocks name no gate run: unaffected.
   - The search for leftover ask wording finds only the test's absence constant: covered.
   - `pattern/PATTERN-test-speed.md:15,34-35,63,65-69` (`tier3` runs by hand only, the operator's call) and `pattern/PATTERN-test-stand-ins.md:69-75` ("a run asks its parent for it"): **not covered** (F1).
   - `internal/gatecli/run.go:444` refuses a run agent only for a package-less `tier2` call. Hub `gate.yaml` `tier3` (lines 34–42) is not `manual`. So nothing refuses a writer's `tier3` run: **not covered** (F1).
   - `darn-template-write.md` Step headings ("Step 1 — Read the task", "Step 3 — Check the entry"): partly covered (F2).
2. **Step 4 item 3 now reads "Run no `lym gate test` yourself beyond step 1's run." / "There are two more exceptions."**
   - `internal/darnengine/spec_test.go:38` and `internal/loomcli/wiring_darn_test.go:306` constants: both updated. See F3 for the trailer.
3. **Doc comments in `stencils.go` and `spec.go`:** consistent with the new fragment. Apart from the stencil PATTERN gap in F1, no other reader is affected.
4. **Commit messages:**
   - `Root-Cause:` on 4715a4b names the defect, the fragment sending the run to a parent that runs no tests: holds.
   - The `Loosened-Check:` trailer on 50af1ab names only `TestWire_DarnRecipe` (F3).
   - No `Pattern-Departure:` trailer.
5. **Declared PATTERN changes:** the directive declares none, so there is nothing to land.

**Findings:**

- **F1 — BLOCKING, design.**
  - Location: `contracts/stencils/darn/darn-fragment-make-change-gated.md:10-13`.
  - Summary: Step 1 tells the writer to run the reported failure's test through `--tier <its tier>` for any tier. Nothing excepts `tier3`, so a failure that names a `tier3` test has the writer start a billed LLM run itself. That breaks PATTERN-test-speed ("No gate runs `tier3`… Running it is the operator's call") and PATTERN-test-stand-ins ("a run asks its parent for it"). The old route through the parent kept that call with the operator, and gatecli does not refuse the run.
  - Evidence: `pattern/PATTERN-test-speed.md:65-69`; `pattern/PATTERN-test-stand-ins.md:69,75`; `internal/gatecli/run.go:444` (the only per-tier run-agent refusal, `tier2`); `_bolt/_lym/config/gate.yaml:34-42` (`tier3` not manual).
  - Fix: keep the run self-served for every other tier, and have a `tier3` test go to the parent through `lym creel post --parent --expect-reply`, or skip the run. Mirror that in the fragment header and the two Go doc comments. The PATTERN constraint outranks the entry's "drop the ask" for that one tier.
- **F2 — LOW, consistency.**
  - Location: `contracts/stencils/darn/darn-fragment-make-change-gated.md:24`.
  - Summary: "beyond step 1's run" means item 1 of Step 4. But the rendered prompt has a `## Step 1 — Read the task` heading with no run, and item 1 itself says "Step 3 settles it" for the template's Step 3. Lower-case "step 1" next to a capitalised "Step 3" can be read as the prompt's Step 1.
  - Evidence: `contracts/stencils/darn/darn-template-write.md:29,46`; fragment `:15,24`.
  - Fix: name it unambiguously, for example "beyond the run item 1 names". Update the two test constants to match.
- **F3 — LOW, consistency.**
  - Location: `internal/darnengine/spec_test.go:38`.
  - Summary: Commit 4715a4b lengthened `gatedNoGateStep`, which the ungated row's `wantNotInPrompt` asserts absent (`spec_test.go:137`). Absence of the longer string is a looser check, and no `Loosened-Check:` trailer names `TestDarnSpec`. The one trailer, on 50af1ab, covers `TestWire_DarnRecipe` alone, and its cause is a string mismatch, not a measurement.
  - Evidence: `git log` trailers over the range; `spec_test.go:137`; `wiring_darn_test.go:306,341-346`.
  - Fix: in both files, use the stable prefix "3. Run no `lym gate test` yourself" without the trailing period. It still matches the gated line and makes the absence check no looser than at base, so no trailer is needed.

Tool calls:
1. Grepped the darnengine, stencil, overview and PATTERN docs for the run wording, and listed the Bolt seed: needed to find doc readers outside the manifest.
2. Grepped PATTERN.md and stencils for `tier3` and the parent-ask rules, and listed the darn engine blocks: needed the rule documents and engine copies the manifest lacked.
3. Read the Claude and Codex `darn-subagents.md`, orch stencil gate mentions, and `internal/darnengine/doc.go`: needed to confirm none describes the changed run.
