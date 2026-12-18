```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the change set for consistency with its surroundings (fix-code-consistency lens).

**Findings**

1. LOW — `internal/gitexec/doc.go:118-119`, the "# Config read" section.
   - The text says `ConfiguredRemoteURL` "fails with ErrRemoteURLNeedsGit where RemoteURL runs git".
   - The fix added a case where that is false: `ConfiguredRemoteURL` now also fails while the system config file's place is unresolved (`remoteurl.go:33-34`, `repoconfig.go:262-266`).
   - In that case `RemoteURL` (`readRemoteURL(..., true)`) asks `git var` once and then reads in process, so it does not run `remote get-url`.
   - The `remoteurl.go` doc names this case and `doc.go` does not.
   - A one-clause addition to `doc.go` would close it. No wrong behaviour follows.

**Sets checked, no finding**
- Callers of the changed `configFor` signature: only `remoteurl.go:47` and `repoconfig.go:116` exist, and both pass the flag.
- Callers of the changed `readConfigFile` and `readRepositoryFormat` signatures: all go through `r.parses`, `parses` or a fresh `configParseCache{}`, and no stale `configFileParses` reference is left in Go or Markdown outside `.scratch` and `.lym`.
- Stale "kept while the file stands" or "parsed once for all worktrees" wording: none left outside the landing summary. The grep did not search the summary, so that check rests on the fixer's edit alone.
- `ConfiguredRemoteURL`'s one production caller, `gitrepo/pushdestination.go:94`, matches the "starts no git" doc.
- `dotgit/doc.go:23` ("starts no git") still holds.

**Calls**
1. `grep` for stale cache wording and the old signatures: to find twin docs and callers that the context did not show.
2. `grep` for `ConfiguredRemoteURL`, "starts no git", `ListConfig` and `readsApart` outside tests: to find other doc and caller sites. This also found `gitrepo/pushdestination.go:94` and `dotgit/doc.go`, which the context did not show.

No throwaway repositories created.
