```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals (F1, F2) that the fixer carried out.

**LOW**: `contracts/orchrole/role-raddle-split.md`, the line "and a replaced bullet with `lym loom decision replace <slug>`, then answer with …".
- **Problem:** the command leaves out `--by parent`, while the `add` command on the line above carries it. The orch copying it as written is refused.
- **Evidence:** `internal/loomcli/decision.go:1328` refuses a replace whose `--by` is not `parent` or `operator`.
- **Also needed:** `replace` takes the whole record through `--from` with `--base-sha256`, and the line says neither. `lym loom decision replace --help` shows both.
- **Origin:** the wording comes from the review's F2 `fix`.

No other findings. The raddle recipe has a `Record-Write` row (`contracts/recipes/raddle-recipe.yaml:2`), so `decision add` is accepted during Raddle-Write, which settles the point F2 left unverified.

I created no throwaway repositories.

Tool calls, each for something the context lacked:
1. Grep of `internal/loomrecipe`, `internal/raddleparser` and `orch-role.md`: whether the orch role's opening line agrees with the role file, and where the raddle recipe lives.
2. Grep for `Record-Write` and `Record-Seed` in `internal` and `contracts`: whether the raddle recipe commits the record before `decision add`.
3. Grep of `internal/loomcli/decision*.go` for the `--by` checks: whether `replace` requires `--by`.
