---
round: 2
focus:
  - "Compare every statement about who may start a whole run of the tmux tier with what `tmuxTierRefusal` and `runsTmuxTier` in `internal/gatecli/run.go` enforce, including calls made through `--gate` keys. Sites: the refusal message and its doc comment, `internal/gatecli/doc.go`, the wanted refusal in `internal/gatecli/cli_test.go` (`TestTmuxTierRefusal`), `contracts/orchrole/orch-role.md`, the `lym loom decision add` help in `internal/loomcli/decision.go`, `contracts/stencils/loom/loom-rubric-code-review.md` and `contracts/stencils/loom/loom-template-arbiter.md`. Do these texts agree with the code and with each other?"
  - "In `contracts/stencils/loom/loom-rubric-code-review.md`, read the Do-not-flag bullet about a fix that needs a whole run of the tmux tier against the rubric's `Scope against the answer key` rule. When the answer key itself asks for such a run, does the requirement reach the run's parent?"
  - "Follow a request for a whole tmux-tier run from the refusal message to the parent in `contracts/orchrole/orch-role.md`, under each autonomy setting, `full` included. Does every path end in an action the parent can take?"
  - "In `contracts/stencils/loom/loom-template-arbiter.md`, where the arbiter records calls with `lym loom decision add --by arbiter`, can the arbiter tell which calls about the tmux tier it may record, and what happens to an asked-for whole run?"
  - "Check the `## Merge danger` section of `_lym/landing/summary.md` against everything the committed diff changes: do the door and the blast radius cover what the diff can break?"
---
