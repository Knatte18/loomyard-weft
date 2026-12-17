```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the change set for F1, F2, F4 and F5.

**Sets left unchecked:** none. I searched the F1 hold literal, the F2 rerun-condition statements and the F4 log mentions across `internal`, `docs`, `cmd` and the summary. For F5, the step-order twins (the `farmssh.go` comments, the `rem` lines, `docs/gate-farm.md`, the summary and the test) were all in context and agree.

**Findings**

1. **MEDIUM**: `docs/gate-farm.md:124` still says a lacking package is the only reason to rerun the script.
   - It reads "a lacking package is the one case that runs the setup script again."
   - That contradicts the F2 text added to the same file's "needs no step there" bullet ("unless the script's last run there registered no task `lymfarm SSH`"), `docs/overview.md:1353-1354` and the new `pair.go:307-308` message.
2. **LOW**: two Go doc twins of the F2 sentence were left as they were.
   - `internal/gatecli/doc.go:436-437`: "A farm machine that trusts this machine's key needs nothing more for a hub, or the setup script run once more when it lacks a package the hub names."
   - `internal/gatecli/farmdoc.go:75`: "One that trusts the key needs no setup step for this hub, unless it lacks a package, which pair names."
   - Neither mentions the rerun for a machine whose last setup registered no task.
3. **LOW**: the F4 text promises more error logging than the keeper does.
   - The text is `docs/gate-farm.md:95` ("The task appends its errors"), the `farmKeeperCommand` comment and the summary's To check by hand bullet.
   - Only a PowerShell throw reaches the `catch`. A non-zero exit from the hold `wsl.exe -u root -e sleep infinity` throws nothing, so it is not logged.
   - If WSL does not start at all, the log gets the point step's `WSL has no address`, not the error from `wsl.exe`.

**Tool calls**
- grep for the hold literal, `keeper.log` and `Write-Host $_`: my context showed only the files the fixer had opened or searched narrowly.
- grep for rerun-condition statements: the fixer's search covered only `docs/overview.md` and `docs/gate-farm.md`.
- grep of `internal/gatecli/doc.go` around its pairing paragraph: the file was not in context.

I created no throwaway repository.
