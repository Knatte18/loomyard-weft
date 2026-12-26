```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals that the fix carried out as proposed (fix-proposal lens).

**LOW: F4, `Update-LinuxCpus` in `lymnet/peerengine/windowshost.go`. The fix overrides a CPU limit on the farm user's slice even on farms that never named gaming CPUs.**
- **Case:** an operator caps the farm themselves with `systemctl set-property user-<uid>.slice AllowedCPUs=0-15` and leaves gaming mode unconfigured.
- **Before the fix:** `held` stayed `$null`, because `Update-Preference` sets it only when the settings name CPUs or an earlier value exists. `Update-LinuxCpus` returned, and the cap stayed.
- **After the fix:** the first settings read of every feed run gives `[string]$null` = `""`, which differs from `$gaming.linux` = `$null`. It then sets `AllowedCPUs` to every online CPU with `--runtime`, which takes precedence over the operator's drop-in.
- **Docs:** `docs/gate-farm.md` now says the script gives all CPUs back, but not that this also replaces a limit the script never set, on a farm that does not use gaming mode.
- **Trade-off:** lifting a hold left by a killed feed needs this unconditional first call, unless the hold is recorded somewhere. The case needs a hand-set slice limit, which I found nothing in the repository asking for.

I built no breaking case for F1, F2, F3, F5, F6, F7 or F8. I created no throwaway repository.

Tool calls:
- `grep` over `docs`, `pattern` and the gate docs for CPU count, hold and `AllowedCPUs` statements: my context had not shown which other texts describe them.
- `sed`/`grep` on `pattern/PATTERN-test-speed.md`, `internal/gatecli/budgetdoc.go` and `internal/gateslot/doc.go`: my context lacked those passages on the lone and unconfirmed CPU rules and `cpu_counts`.
