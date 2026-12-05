```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced each function and branch the diff changes with a concrete input.

**Cases run**

- **Describe row `gates`: `[clean, description]` in the darn, hardener, jacquard and sampler recipes and the tapestry fixture.** `describeEntry` → `resolveGateSpec("Describe", …)` → `resolvePlainGateClosure("clean")` needs an absolute `env.WorktreeRoot`. The run wiring sets it (`internal/loomcli/wiring.go:438`, `darnwiring.go:352`, `landingdeps.go:123`), so construction succeeds. Correct.
  - **Clean worktree.** The code worktree holds the `_lym`, `.lym` and `.scratch` symlinks. `git status --porcelain -z` omits them because `.git/info/exclude` lines 7–9 exclude them, so `DirtyPaths` is empty and the gate passes. The description `_lym/landing/summary.md` lives behind the `_lym` link in the weft repository, so the code worktree's status never sees it. Correct.
  - **The lead edits `internal/gatecli/doc.go` and ends its turn.** The gate fails and names the path. The `GateSpec` is re-consulted in order at every arrival (`shuttleengine/gate.go:115`), so a later fix to the description that dirties a path is caught at the next arrival. Correct, except for the wording of the re-prompt (F1).
  - **Clean-gate attempts exhausted (3).** The row ends Stuck. `NewDiscussionWrite` commits only the description, in the weft repository, and the code file stays dirty. The run halts at Describe, before PR-Review and Finalize. A resumed run re-spawns the session under the same gate. Consistent with the change description.
  - **`git status` itself fails.** `NewCleanGate` returns a wrapped error and reports no finding. Correct.
- **`TestRecipe_DescribeRunsTheCleanGateFirst`**
  - A recipe with no Describe row is skipped. `describeRows == 0` catches an empty match.
  - A Describe row with no `gates` gives `names = nil`, so `DeepEqual` fails with a readable message.
  - The `g.(map[string]any)` assertion is safe for parsed recipe YAML.
  - Correct.
- **`TestEscalation_PerchBudgetOneWithAutoAccept`:** Describe is replaced by `fakeAlwaysDoneProducer`. `describeDone` is still counted from the history entry, which the fake records as Done, so the "accept reaches Describe" assertion still holds in both arms. Correct.
- **`TestDarnVerifyBudget` `want` maps:** they now read `{"clean":3,"description":3}` for Describe in darn and sampler. Each map matches its recipe's row. Correct.

**Findings**

- **F1. MEDIUM, design.** Location: `contracts/recipes/*.yaml`, the Describe `gates` entry `clean`; the cause is in `internal/loomshed/cleangate.go:28`.
  - **Summary:** the clean gate's re-prompt tells the Describe lead to commit, which the Describe stencil forbids.
  - When the gate holds the Describe lead, the findings it sends are `verifytree.UncommittedFindings` (`internal/verifytree/verify.go:356`): "Commit each one that belongs to the change, delete the rest". The row's gate entry carries no `Reprompt` or findings override, so the Describe session gets the same text the writer and fixer get.
  - That contradicts the Describe stencil's "Never commit" and its new "put each changed file back as the task branch holds it" (`contracts/stencils/landing/landing-template-describe.md:84-87`).
  - A lead that follows the newest instruction, the gate's, and commits the edit passes the clean gate. An unreviewed source edit then lands after Code-Review. That is the outcome the change description's design decision says this diff prevents ("a source edit it commits would land unreviewed").
  - Evidence: `internal/loomshed/cleangate.go:28`, `internal/verifytree/verify.go:356`, `internal/shedrecipe/entries_describe.go:34-57`.

No other findings.

**Tool calls**

1. `git check-ignore` on `_lym`, `.lym` and `.scratch` in this worktree and the earlier run's, plus `loomcli/wiring.go:425-445` and the `reviewDir` paths. My context lacked how the symlinks escape `git status`, whether `WorktreeRoot` is set for the run's Env, and where the Describe review writes.
2. `git status --porcelain=v2`, `hash-object` and `diff` of the earlier run's `internal/gatecli/doc.go`. Earlier output had shown it as modified with an empty diff, and I needed to rule out a state that a restored file could not clear. The file is clean there now, so this is no finding.

I created no throwaway repositories.
