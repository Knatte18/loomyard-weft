```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency lens: checking that the change set agrees with its sibling decisions, criteria and cross-references.

1. **MEDIUM**: D12, the added sentence "The caller rewrites only the copy it sends: its own invocation dirs stay for `emptyTierFailure`, `noTestNotice` and the record's `RunDir`".
   - The sentence before it is unchanged and still says the caller "renders the tier's commands as today, with the farm's `tree` as the worktree root". Read that way, the caller's own rendering already holds farm paths, so there is no caller-side copy left to keep.
   - The record's `Command` is not covered either. It is built from the rendered commands (`record.Command = strings.Join(commands, "; ")`, `internal/gatecli/tierrun.go` near `:216`), so it would hold farm paths while `RunDir` holds caller paths.
   - Two ways out: the caller renders against its own root and rewrites a copy under `tree` for sending, or D12 says which form `record.Command` keeps.
2. **LOW**: D2, "creates a desktop shortcut whose fixed target is `wsl -d Ubuntu -u root -- bash /var/lib/lym-farm/start`".
   - The same D2 paragraph says the pairing carries "the install directory", and the script is written "to `start` in the install directory".
   - D11 calls `/var/lib/lym-farm` only the default ("`/var/lib/lym-farm` by default and named in `internal/lymdirs`").
   - A pairing that names another install directory gets a shortcut pointing at the wrong script. The target should name the pairing's install directory, or D2 should say the install directory is fixed on Septim.
3. **LOW**: Constraints, the non-root mode line, unchanged: "skips the run-user creation, the tmpfs mount and the uid drop".
   - D11 now adds a second set of tmpfs mounts, the masks over `/run/WSL`, `/mnt/wslg`, `/tmp`, `/var/tmp` and `/dev/shm`. The D11 tier1 criterion expects those masks to run in non-root mode ("sees each masked path empty").
   - "the tmpfs mount" now reads as if non-root mode skips the masks too. It should say "the RAM root's tmpfs mount", as the later "the tmpfs mount (the RAM root seam)" line implies.

No further tool calls made.
