```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set agrees with its sibling code, docs and tests, and that each finding's set is covered.

Findings whose set I left unchecked: none. F1 is decision-class and was not fixed, and F7 names a single site.

1. **MEDIUM**, `lymnet/farmserve/doc.go:44-45` (not updated after the F4 change).
   - The package doc still says "A WSL distribution is told by its kernel's release naming Microsoft. That is the one sign a server started from a systemd unit with interop off sees."
   - `probeInWSL` now also counts the WSLInterop file, so the doc describes detection the code no longer has.
   - The same change reached `docs/gate-farm.md`, `ProbeMachine`'s doc and the change description, but not this twin.
   - Line 48 ("The interop probe reads that setting, never WSL's binfmt entry") is still true of the interop probe. Since detection now reads that entry, a clause separating the two would avoid a misreading.

2. **LOW**, `lymnet/farmserve/doc.go:43` (not updated after the F5 change).
   - It says the swap way forward off WSL turns swap off "in /etc/fstab on another machine".
   - `probeSwaps` and `docs/gate-farm.md:854-855` now also name the systemd swap or zram unit.

The other searches (swap way forward, WSL detection and probe docs, flag tallies, `sources.yaml`) turned up no further stale twin.

Tool calls:
- grep for swap way-forward mentions: my context held only some of the files that mention them.
- grep for WSL detection and probe docs: package docs and `docs/` outside the changed spans were not in my context.
- `sources.yaml`, package-doc grep and tally grep: none of these had been shown.
- read of `lymnet/farmserve/doc.go:35-56`: the file was not in my context.
