```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens on `gitTagListsOnly` and the `doc.go` line in `9f75b67..94fdd9d`.

**Branches run (as the audit reads the words, then compared with real git in a throwaway repository)**
- Empty args (`git tag`): `listMode` and `hasOperand` stay false, so the function returns `!hasOperand`, true. Correct.
- `--sort=-v:refname` with no operand: it is in no option map, so it is skipped and the function returns true. Git ran it as a list (rc=0). Correct.
- `--sort -v:refname`: `gitTagValuedListOptions` takes the next word as the value, so there is no operand and the function returns true. Correct.
- `--format='%(refname:short)'`: the quotes keep it one word, so it returns true. Correct.
- `--sort=-v:refname v1`: `v1` is an operand, so it returns false. Correct: git would create `v1`.
- Bare `--` as the last word: `!hasOperand && i == len(args)-1` gives true. Git listed (rc=0). Correct.
- `-- v1`: `--` is not the last word, so it returns false. Correct: `v1` would be created.
- `v1 --`: `hasOperand` is true, so it returns false. Correct.
- `-l -- v1`: list mode is on, so it returns true. Correct.
- `--sort --`: `--` is taken as the sort value, so there is no operand and it returns true. Git took `--` as the value and failed ("unknown field name: -", rc=128), writing nothing. Correct.
- `--del` (abbreviated `--delete`) with no operand: it is in no map, so it returns true. Git exited 0 and deleted nothing. Correct.
- `-` alone: it starts with `-`, so it is not an operand and the function returns true. Git refused it ("'-' is not a valid tag name", rc=128) and wrote nothing. Harmless.
- `-d`, `-m x`, `-ln v1`: the writing-option check or the short-cluster check returns false. Unchanged and correct.
- `--sort=$X`, where `X="refname v9"` was set earlier in the same command: wrong. Details below.

**Finding 1**
- severity: BLOCKING
- class: design
- location: `internal/burlerengine/cluster.go:680-701` (`gitTagListsOnly`)
- summary: An option-only `git tag` whose option word the shell may split now passes the audit, though the split can add an operand that creates or deletes a tag. Before the diff, a call with no list-mode option counted as mutating, so this is a regression.
- Two forms reach the hole:
  - `--sort=$X` or `--$X`: the word starts with `-`, so it is never marked as an operand.
  - `--format $(cmd)` or `--sort $X`: the word is skipped as the option's value.
- How the audit gets there: `X` holds a space, so `shellVariables.expand` (`shellwords.go:177-183`) leaves `$X` unexpanded and puts the word in `splitting` (`shellwords.go:79-80`). But `gitTagListsOnly` receives only `invocation.args` (`cluster.go:332`) and never reads `invocation.splitting`, so `hasOperand` stays false and it returns true at line 700.
- Proof from git: `X="refname v9"; git -C $d tag --sort=$X` exited 0, and `git tag -l` then printed `v9`. The tag was created.
- Fix: when not in list mode, count the call as mutating if any argument is in `invocation.splitting`. That needs the splitting set passed in, or a check at the call site, `cluster.go:332`.

No other branch the diff adds or changes produced a wrong result. The function has no error paths and keeps no state.

**Tool calls**
1. I ran a Bash command in the throwaway repository `.scratch/gitcheck-code-correctness`, since created and removed with `rm -r`. It checked how git itself treats an option-only `git tag`, a bare `--`, `-`, `--sort --`, a split `--sort=$X` and an abbreviated `--del`. My context held only the audit's reading of these commands, not git's behaviour.
