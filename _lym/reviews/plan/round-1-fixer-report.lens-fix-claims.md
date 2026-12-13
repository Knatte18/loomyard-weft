```yaml
lens: fix-claims
outcome: reported
```

Task: check the facts and behaviour claims in this round's plan edits (fix-claims lens).

**LOW — card 7 (`07-gitshim-reading.md`), Reading, second bullet:** `--shallow-file` is listed with the options taking "`=` or a separate value", but git 2.53.0 has no `=` form for it.
Evidence: in a throwaway repository, `git --shallow-file=x rev-parse --git-dir` answers `unknown option: --shallow-file=x`, rc 129.
An implementer would record `--shallow-file=…` as a known option. By the card's own "any other option" bullet, that call should pass whole for git to reject. No wrong behaviour ships, since real git refuses it either way.

No other findings. These claims hold:
- **Hooks path:** `rev-parse --git-path hooks` under `-c core.hooksPath=…` answers the override. `config --get` under the same `-c` answers that `-c` value too. `confinedArgs` leaves `config` unchanged, so the card's gitexec read sees the repository's value.
- **Environment:** `childEnv` drops `GIT_DIR` and `GIT_WORK_TREE`, and appends `extraEnv` after them.
- **Root pre-run:** the steps the card names start no git process; `lymcwd` resolves in process.
- **`gitexec`:** the version probe is cached once per process.
- **Repo lookup:** the `rev-parse` form with `--git-dir=` and `--work-tree=` answers correctly from outside the work tree.
- **Smaller claims:** `docs/overview.md` lists the broker verbs in two places, and the tier0 figures add up to 1.0 s.

I created `.scratch/gitcheck-fix-claims` (holding `s` and `other`) and removed it.

Tool calls (2 of 6):
1. One Bash probe of git 2.53.0 (`--git-path hooks`, `config --get`, `rev-parse` with `--git-dir`, `--shallow-file=`): my context had no run of git's behaviour.
2. `rm -r .scratch/gitcheck-fix-claims`: cleanup.
