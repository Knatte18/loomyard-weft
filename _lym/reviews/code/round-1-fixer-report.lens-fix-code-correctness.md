Task: fix-code-correctness check of the F1 and F2 test changes in `internal/loomcli/smoke_prebootstrap_integration_test.go`.

**Finding 1: LOW.** The stamp check in the llm-driver start case still cannot fail.
- **Changed text:** `requireStartRefusal`'s final `hubStampPath` check, as the llm-driver subtest runs it.
- **Evidence:**
  - Only the go-driver start subtest now removes the stamp before calling `requireStartRefusal`.
  - The go-driver start rewrites the stamp, so the llm-driver start finds it already present.
  - The same check therefore passes in the llm case whether or not that start reconciles.
- **Scope:** F1 named only the go-driver subtest, and the go-driver case now does pin the reconcile.
- **Cost of closing it:** one more `os.Remove` before the llm start. It would not weaken anything.

**Checked, no finding**
- **F1 walk-through.** Resume writes the stamp, and the removal succeeds. Start's pre-run reconcile at `cli.go:300` runs before the verb, writes the stamp again, and reed Up refuses. The end check then passes, and the fixer's gate run confirmed it.
- **F2 walk-through.** The `%q` in `reedengine/mouse.go:22` embeds the raw value `not-a-mouse-value`, and the passing gate run shows it reaches the start output.
- **Red-check.** With the `cli.go` reconcile disabled, the tests fail:
  - The resume subtest fails at the stamp check.
  - The go-driver start subtest fails at the `os.Remove` `Fatalf`, because resume never wrote the stamp.
  - The llm-driver start subtest fails at the stamp check.
- **What the red-check shows.** The go-driver start failure came from the resume step breaking first, so it did not isolate start's own stamp write. The reconcile sits in a pre-run shared by every verb, so a break confined to start would be a different code path. This is not a finding.
- **Callers.** `requireStartRefusal` has two callers, both in this test, and both are covered by the passing run.

**Tool calls:** none, since the context already held everything the lens needed.
**Throwaway repositories:** none created.
