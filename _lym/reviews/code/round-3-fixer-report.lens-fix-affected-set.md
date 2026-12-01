```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

F1's premise is the set of readers that search known config directories: `CarryTranscript`, `CheckResume`, `registryDirs`, `LocateSessions`, `sessionProjectDir`, and the prober's liveness check through `registryDirs`.

- **Coverage:** every one reaches `knownConfigDirs` (`transcriptread.go:175`, `:243`, `resume.go:42`, `:74`, `:158`, `prober.go:30`). All of them now get the recorded-directory source through `addAccountConfigDirs`.
- **Other enumerators:** no production site lists config directories except through `knownConfigDirs`. `retiredAccountConfigDirs` has the single caller, `transcriptread.go:97`.
- **Not checked:** I did not re-check that the hub's `Dirs.Anchor` matches the Runner's `anchorPath`. The parent's context already read it, in `fabricengine.ConfigDirs` and `hubgeom`.

Calls made:
1. Grep for `knownConfigDirs`, `retiredAccountConfigDirs`, `addAccountConfigDirs` and `registryDirs` in non-test Go files, to confirm every config-directory enumerator goes through the changed path. The context held only the `transcriptread.go` callers.
