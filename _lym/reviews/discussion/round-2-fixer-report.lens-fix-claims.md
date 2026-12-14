```yaml
lens: fix-claims
outcome: reported
```

Task: as the fix-claims lens, check that each claim the fix added or rewrote holds against the code at HEAD.

no findings

What I checked:
- **D1, mirror never writes the installed-plugins record.** Holds. `mirrorFiles`/`copyEntry` write only the target directory. Under `tools`, `installed_plugins.json` is never referenced. It appears only in `internal/shuttleengine/claudeengine` (scope.go:54, usersetup.go), which is not the mirror.
- **D1, git mode mapping (owner execute bit gives 100755).** Holds. It matches git's own rule (`S_IXUSR`).
- **D3 Bound, a tented session cannot write the pin.** Holds. `tentGuards` puts `userStateDir` in `guard.paths` (tenterreach.go:82). `checkStart` refuses any policy that lets a start write or redirect a guarded path "or a file or directory beneath" (tenter.go:186, 196-197). So a directory under the state dir is covered.
- **D4, `updater.connected` removes the previous binary otherwise, "as today".** Holds. It removes it unconditionally on a swapped start's first connection (update.go:365-378).
- **D4, `--repin` refusing in a tent whether or not a listener is live.** This is a new rule, not a claim about today's code. The fix does not say current code does this. Today's `runFarmStart` refuses only when no listener is live (farmssh.go:571-578).
- **D2, Neve has no container tool.** This rests on the review's `which docker podman` check. I did not re-run it.

Tool calls beyond context:
1. grep for `installed_plugins` in tools/internal, plus tenterreach.go:100-140: to check the mirror claim and how `guard.paths` is built.
2. tenterreach.go:40-54 and the `guard.paths` use: to find where guarded paths are enforced.
3. tenterreach.go:30-40 and tenter.go:170-200: to confirm a write grant to a guarded path, or anything beneath it, is refused.

No throwaway repositories created.
