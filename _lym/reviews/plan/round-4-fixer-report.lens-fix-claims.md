```yaml
lens: fix-claims
outcome: reported
```

No findings.

Lens fix-claims: I checked the claims the fix added or rewrote against the code at HEAD.

- **Card 12, `lackingRootSteps`:** `internal/peercli/start.go:73` has the signature `(d deps, dirs, record, farmUserPending bool)`. It takes the distribution name from `d.wsl()` and passes it to `peerengine.LackingRootSteps`, as the card says.
- **Card 12, `agentname`:** `FormatMachineAddress(machine, name)` (`internal/agentname/agentname.go:219`) returns `machine + "::" + name` and validates neither part. `RoleOrch = "orch"` is at line 52. The composition `FormatMachineAddress(peer, "<shortname>:"+RoleOrch)` holds.
- **Card 9, `InWSL`:** `wslDistro` (`internal/peercli/start.go:43-52`) checks `WSL_DISTRO_NAME`, then the `WSLInterop` file, then the lower-cased kernel release for `wslKernelMark`. The card's three checks match. The path and mark are constants in `internal/desktoplauncher` (`WSLInteropPath`, `KernelReleasePath`) and `wslKernelMark` in peercli, which supports the card's point that `lymnet` must declare its own.
- **Card 6, `farmInstallCommand`:** it is the one writer of the `sudo apt-get install --no-install-recommends` command (`internal/gatecli/farmlacking.go:58`). It is called from `farmLackingWarning` (`farmlacking.go:54`) and from the lacking line in `internal/gatecli/pair.go:304`. I did not open the function around `pair.go:304`, so that it is `runFarmPair` is assumed.
- **Cards 2 and 7, `FarmOf` and `SystemPackages`:** `gateslot.Config.Languages` is a `langtable.Table` (`internal/gateslot/config.go:75`). `Table.FarmOf` and `Farm.SystemPackages` exist (`internal/langtable/langtable.go:344,588`), and `farmSetupPackages` reads them the same way.
- **Hub's farm language:** `cfg.Language().Gate.FarmLanguage` is reachable from `gateslot.Config`, so card 7's reader can get it without gatecli's unexported `farmLanguage`.

Unverified, and not caused by the fix: `farmSetupPackages` also adds `farmToolPackages` (`git`, `tmux`) to the list `pair.go` checks as lacking. Offers carry no such base packages. Card 6's claim that the peer setup script installs everything a lacking line names therefore depends on that script's base packages covering `git` and `tmux`. `lymnet/peerengine/setup.go:361` installs `$missing` from a list I did not read. This is the base-package assumption the review already stated, not new text from the fix.

Tool calls made:
1. Read `lackingRootSteps`, `wslDistro` and `FormatMachineAddress`, and grepped for `farmInstallCommand` callers and `farmLanguage`, because the context holds the cards but not the code.
2. Read `farmToolPackages` and `setup.go:361`, and the `pair.go:296-306` context, to check the base-package assumption and the second caller of `farmInstallCommand`.

I created no throwaway repositories.
