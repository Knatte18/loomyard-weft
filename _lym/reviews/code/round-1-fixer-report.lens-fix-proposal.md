```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fixer carried out (F1–F6) through the fix-proposal lens.

1. LOW. Changed text: `heddleengine.ShellDirectoryRule` in `internal/heddleengine/shipped.go`, which the F1 proposal asked for and both engines' passages now use.
   - Summary: the brief reads only the shipped store, so a hub that overrides `lym-shell-directory` has its sessions copy a rule that differs from their own instruction file.
   - Evidence: `Layers.Ordered` in `shipped.go` swaps in the override text when `heddle.lym_override` is on. `refuseShipped` tells users to tune shipped text with `lym heddle set &lt;slug&gt; --layer` override. `ShellDirectoryRule` reads `shippedStore.Get` directly and never sees `Overrides`.
   - Case: an operator overrides the rule to add a fourth alternative. The rendered `CLAUDE.local.md` shows four alternatives, but every subagent brief still carries the shipped three.
   - The single source is the shipped layer, not the layer in force. Either document that, or leave it as an accepted gap.

2. LOW. Changed text: the Codex `subagentPassage` when effort is empty and skills are non-empty. The F2 proposal said to emit the skills sentence even without an effort.
   - Summary: the passage then reads "Write this rule into the brief of each fresh subagent you spawn: Never `cd`: … The brief also names those of your skills that fit the child's work … A child that writes or reviews code …".
   - Evidence: the only sentence that introduces "the child" is the effort sentence ("so the child runs on your model"), and it is dropped when effort is empty. With no effort, "the child" and "A child" have nothing to refer back to.
   - `usersetup_test` runs this exact path (no agents effort, `Skills: scribe:prose`), so this text ships.
   - Fix: say "subagent" in place of "child" in the skills sentence, or open it with "Each fresh subagent's brief also names …".

The other proposals hold:
- **F3:** the explicit subject removes the "Its" ambiguity. The double colon ("…spawn: Never `cd`: reach…") is awkward but unambiguous.
- **F4:** dropping the claim is the honest option.
- **F5, F6:** additive wording only. I found no case where they make the artifact wrong.

Throwaway repositories created: none.
Further tool calls: none.
