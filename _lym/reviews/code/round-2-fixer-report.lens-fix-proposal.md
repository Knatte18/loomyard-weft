```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fix carried out (the fix-proposal lens).

**1. MEDIUM: `build.go` switched back to `exitCodeOf`, against the crash wording and `_lym/landing/summary.md`**

A build whose process is itself ended by SIGABRT or SIGSEGV now reads as exit 1, so the crash is not named.

- **Case:** `sh -c "<prelude>dotnet build …"` execs its last command (dash and bash can both do this), and `dotnet` then aborts.
- **Evidence:** `exitCodeOf` (`internal/gatecli/run.go:957-968`) maps any negative `ExitCode()` to 1. `gaterun.TierExitCode` (`internal/gaterun/attempt.go:193-209`) maps a crash signal to 128+n.
- **Effect:** `noTestRanReason` gets 1, so `crashSignalOf(1)` returns "" and there is no "as its toolchain crashed". A blocked build prints no runner-crash line either, so `TestGateRedFirst_Dotnet` fails with the wrong-verdict message.
- **Stale claim:** the summary says the test reports a host crash "when the build crashes". That holds only when the build command exits 128+n itself, or its shell reports it that way.
- **Limits:** the originally reported crash did read 134 under `exitCodeOf`, so that observed path is covered. I did not check whether the fixture's build command is exec'd by the shell.
- **Possible change:** the review's `fix` and the ruling both order `runBuild` back to `main`'s single run, and the review also names this switch. Keeping only `gaterun.TierExitCode` would depart from them. The alternative within them is to narrow the summary's claim.

**2. LOW: `crashSignalOf` and its `syscall` import kept in `internal/gatecli/build.go`**

Nothing in `build.go` calls the function any more. Its callers are in `tierrun.go` and `redfirstdotnet.go`, while the file header says `build.go` runs the shared build step. The helper now sits in a file that does not own its concern; `redfirstdotnet.go` could hold it without touching the `tierrun.go` ratchet.

Throwaway repositories: none.

Tool calls: one `grep` for `exitCodeOf`, `TierExitCode` and `NewShellChild`, because my context held none of their bodies.
