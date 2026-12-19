```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer's proposals the fixer carried out as proposed. Two findings.

1. **MEDIUM**: card 11 step 7 and card 19 step 6, the F2 sentence "A test newly listed under no coverage failed its own run, often over a deleted helper, and is fixed or restored."
   - A run can be listed under no coverage without failing. `notJudgedReason` in `internal/testcover/verdict.go` returns skipped, failed, out of process, unresolved or no blocks, and only one of these is a failure.
   - For example, a `TestWindowVerbs_TmuxCalls` that newly lists as unresolved or skipped after card 11's folds would be read as failed, with nothing to fix or restore it to.
   - The sentence should say to read the listed reason and act on it, fixing or restoring only for a failure.

2. **MEDIUM**: card 11 step 7 (and card 19 step 6), the F2 sentence "The proof that no deleted test was the only holder of a rule is that each report-driven deletion came from the first run's `Removable` set."
   - `Judge` computes `Removable` by decrementing block counts over the removable tests only, so it assumes every non-removable test stays.
   - Card 11's new step 4 then deletes non-removable tests "whatever the report says". If removable test A and non-removable test B are the only two holders of a block, step 2 deletes A and step 4 deletes B, and the block has no holder left.
   - Card 19 step 3's D7 deletions have the same effect.
   - Membership in `Removable` therefore proves nothing about the combined cut. What holds each rule is the per-test read: a kept row or flow holds it. The "proof" sentence should say that, and limit the `Removable` guarantee to step 2's deletions taken alone.

3. **LOW**: card 14, F3 addition of `internal/reedcli#pwshBinaryPath` to `**Edit:**`.
   - The Intent says "The shared helpers listed under `**Edit:**` move into the rig verbatim, with their doc comments".
   - `pwshBinaryPath` is now in that list. It already lives in `smoke_test.go`, and the next bullets order its doc comment rewritten, so the sentence is false for it. It should be excepted there.

Nothing found against the F4, F5, F7, F8 and F9 proposals. For F8, `TestTerminalWindowTitle` has no prime-error case, so dropping that row loses no existing coverage.

Tool calls (no throwaway repository created):
- One Bash call reading `internal/testcover/verdict.go`, the process-state setters in reedengine's `_integration_test.go` files and plan card 15; none was in context.
- One Bash call reading `internal/reedcli/terminalwindowtitle_integration_test.go`; its cases were not in context.
