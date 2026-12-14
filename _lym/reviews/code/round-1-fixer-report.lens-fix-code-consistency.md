```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its siblings, docs and cross-references.

**Sets left unchecked**
- F11: `internal/lymrelease/install_test.go:406` also reads `lymtemp.Dir()`. I didn't open it, so I don't know whether it depends on parallel siblings the way the stalled-fetch row did.

**Findings**

1. **LOW**: the F10 change in `tools/deploy/main.go` `programs`.
   - **Summary:** the deploy command's package doc still says every production `lym` is linked statically.
   - **Evidence:** `tools/deploy/doc.go` says "The production lym is linked statically, so it runs on a machine whose C library differs from the builder's." `programs` now skips `staticLinkFlags` when `runtime.GOOS == "darwin"`.

No other findings.

**Tool calls**
1. Searched for lists of the credential directory's contents (F13). My context held only the two sites the finding and fix named.
2. Searched for statements about the static link (F10). The docs that describe it weren't in my context.
3. Searched for restatements of the probe, release, signing and dev-build behaviour (F1, F2, F3, F9). Those docs weren't in my context.
4. Searched for callers and docs of the listener start lock and the replacing start (F7). Only `farm.go` and `pair.go` were in my context.
5. Read `tools/deploy/doc.go`, the release and listener passages of `docs/overview.md`, the `replace-listener` passage of `internal/gatecli/doc.go` and the `CredentialDirName` comment. None had been read.
6. Searched for other tests reading the shared spool directory (F11) and for leftover cause or marker literals (F1, F9). The other test files weren't in my context.

I created no throwaway repositories.
