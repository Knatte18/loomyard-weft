```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal lens: I tried to break each proposal the fixer carried out. The code proposals held up (F2, F4, F9–F15, and the F8 batching); I found two `LOW` problems, both in the change description's table.

1. **LOW**: `_lym/landing/summary.md`, "The processes left, by subcommand", rows `branch` and `tag`.
   - **Problem:** "a few `--show-current` reads left as they were" and "`--list` reads left as they were" give no reason for keeping those reads on git.
   - **Evidence:** F6's `fix` asks for "each read subcommand marked moved in process or kept on git with the one-line reason". The census shows `branch --show-current` 4 times and `tag --list` 7 times in fabricengine.

2. **LOW**: same table, row `symbolic-ref`.
   - **Problem:** the reason, "writes of `HEAD`, and reads of it that must also work on a ref backend go-git cannot read", does not cover every call counted in the row.
   - **Evidence:** the census also has `symbolic-ref refs/remotes/origin/HEAD` twice with no target argument. That reads `origin/HEAD`, not `HEAD`, apparently through `SymbolicRef` (`refscan.go`); I did not trace the caller.

F8 check: with git 2.53.0, `reflog expire refs/heads/nolog refs/heads/main HEAD` errored on `nolog`, exited 255, and still expired both `main` and `HEAD`. The new doc sentence on `ExpireUnreachableReflog` therefore holds.

Tool calls:
- One Bash run of a multi-ref `reflog expire` with one bad ref. My context held no observation of how git behaves there. It created and removed `.scratch/gitcheck-fix-proposal`.
