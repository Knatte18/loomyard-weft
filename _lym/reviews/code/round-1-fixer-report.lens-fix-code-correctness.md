```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed.

**Findings**

1. **LOW**: the sentence added to `docs/overview.md` and `internal/gatecli/doc.go`, "It replaces in the same way a listener that records a farm lacking only a release…".
   - "In the same way" follows "leaves one with an active run to drain", so it says an awaiting listener with an active run drains.
   - It does not drain: it runs the installed binary on the current config, and no `farmcore.ListenerDrain` case fires for it.
   - The listener stays up, and its farm gets the release only at its next connection. The `replace-listener` Long help says this correctly ("left as it is").

2. **LOW**: the wiring line `facts.AwaitsOwnRelease = slices.ContainsFunc(record.HeldFarms(), …)` in `internal/gatecli/farm.go#decideListenerReplace`.
   - Deleting it brings F1 back, and the two new `TestReplaceListener` rows still pass, since they exercise only `farmcore.ReplaceListener`.
   - `selfexec.LymBinary` refuses the test binary (`internal/selfexec/binary.go:29-38`), so `decideListenerReplace` cannot be unit-tested as written.
   - The fixer-report should say the wiring is untested.

**Checked and correct**
- **`ReplaceListener`:** a live, config-serving, same-binary listener with an awaiting farm gives `ReplaceEndAndStart` with no active run and `ReplaceLeave` with one. With the mark unset it still gives `ReplaceStart`. Both new rows were seen failing before the implementation.
- **`decideListenerReplace`:** a read or token failure returns before the new line. A lost farm's `Farms` are emptied (`lymnet/farmlisten/accept.go:390`), so a dead connection leaves no mark behind.
- **Callers:** the only one is `replaceFarmListener`, which decides again under the start lock. The deploy's `startListeners` only prints the verb's output.
- **`update.go`, `!otherPin && !refused`:** a pinned or refused farm is no longer marked. `refused` requires a held release matching the installed `lym`, where `awaitsOwnRelease` is already false, so a newly installed build that fixes a refused release is still marked.
- **`farmchoice.go`:** `ReleaseGateKeyName` changes only the cause text.

I created no throwaway repository.

Tool calls:
1. Read `tools/deploy/release.go` (`startListeners`) and grepped the `Farms` writes in `lymnet/farmlisten`. My context had neither the deploy's handling of `leave` nor how a lost farm's record is cleared.
