```yaml
lens: fix-code-consistency
outcome: reported
```

Task: I checked whether the F1/F2 fix commit (7b5f31f56) agrees with its surroundings and covers every site in each finding's set.

Findings whose set I left unchecked: none. F1's searches turned up no other text claiming a raddle agent asks only those two things. `orch-role.md:44` opens the role file on any question from a raddle agent, which agrees. F2's parent asks in `raddle-template-agent.md` (lines 34 and 141, plus approval) are all covered by the new role text.

LOW: `contracts/orchrole/role-raddle-split.md`, the last sentence of the second-ask paragraph
- The two record verbs are written unevenly. `add` is given as `lym loom decision add <slug> --by parent`, but `replace` is the bare `lym loom decision replace <slug>`.
- `replace` takes the same `--by` flag (`internal/loomcli/decisioncmd.go:163`, "who made the call: parent, operator or arbiter"). An orch copying the pattern would leave it off.
- I infer that an empty `--by` is refused: `decisionreplace_test.go:260` sets an invalid value as a refusal case, but I did not read the validation code.
- The verb also needs `--from`, `--base-sha256` and `--title` (from the `--help` output in context). Adding `--by parent` and pointing to `--help` for the rest would be enough.

Tool calls:
1. grep of raddle mentions in the stencils, orchrole and relay, agentname and loom sources: my context held only some of those files.
2. grep of the raddle agent stencil, `raddletable.go` mode rules and the autonomy stencils for parent asks: context showed only parts.
3. grep of the proposal spec, `orchrole.go` and `orchengine/prompt.go` for other raddle-split descriptions: not in context.
4. grep for `--by` flag handling in `internal/loomcli/decision*.go`: context had only the help text.
5. grep for uses of the `by` value in the decision command and replace files: needed to judge whether omitting `--by` is refused.
