```yaml
lens: fix-claims
outcome: reported
```

This lens checked the factual claims in the fixer's change set against the code at HEAD.

no findings

Claims I checked, all of which hold:
- **Card 5:** the scripted `ProcessCap` only has to return its line, because `runTierCommands` prints `stops.processCap` itself (`internal/gatecli/tierrun.go:185`). Memory-guard kill lines are printed only by the guard (`memoryguard.go:287`), so the scripted `MemoryGuard` must write them. `TestProcessCap` and `TestMemoryGuard` exist (`processcap_test.go:54`, `memoryguard_test.go:105`).
- **Card 6:** `runTier` reaches `runTierChecked` and then `checkStrayFiles` (`tierrun.go:84`, `:112`). So `TestRunTierStrayFiles` covers the folded check, including its exit-kept and no-repo rows.
- **Card 8:** a 32 KiB chunk in base64 is 43,692 bytes; with the field names and offset it stays under 44 KiB and under the 64 KiB cap.
- **Card 12:** `internal/testkit/doc.go:9` and `enforcement_test.go:63` already admit `lymbin`'s `os/exec` import and leave its bound to the package doc. Opening `/dev/tty` without a controlling terminal fails at once (ENXIO).
- **Card 15:** `machinename.Hostname` is `func() (string, error)` (`machinename.go:165`), which matches the seam's type.

Calls made:
1. Grepped the guard tests, the `printLine` call sites and the `tierrun_test` seams, because my context lacked who prints the cap and kill lines.
2. Grepped `runTier`, `runTierChecked` and `checkStrayFiles`, because my context lacked the call chain behind card 6's coverage claim.
