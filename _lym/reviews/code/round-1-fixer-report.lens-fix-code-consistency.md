```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F1, F2 and F5 change set for sibling, doc and test consistency.

Every site I searched under each finding's key agrees with the fix, except for stale doc prose in `gitexec/doc.go`.

**Findings**

- **LOW** — `internal/gitexec/doc.go:116-117`. The package doc was not updated for F1 and F5. It says "RemoteURL reads a remote's URL from the same config… It runs that command for a remote with no URL or a URL rewrite git refuses."
  - **Stale:** after F5, `RemoteURL` also runs git for a name no local or worktree entry configures. After F1, the in-process half is an exported `ConfiguredRemoteURL` with `ErrRemoteURLNeedsGit`, and `gitrepo` uses it with its own runner as the fallback. The doc mentions neither.
  - **Evidence:** the `remoteurl.go` doc comments were updated, and `_lym/landing/summary.md` was too, but this doc was not.

- **LOW** — `internal/dotgit/config.go:93-98`, the `ListConfig` doc. It lists the `ErrConfigUnsupported` causes as "a file git refuses or a hasconfig condition". `readFile` and `readRepositoryFormat` now also return it for a file git accepts but reads differently (`readsApart`: a tab between words, a NUL byte).
  - **Evidence:** the new `if parse.readsApart` branches at `config.go:~250` and `~330`. The wording was imprecise before the fix (the tab case already existed). The fix touched exactly this behaviour and left the doc as it was.

**Sets rerun, no finding**

- **F1 (callers of `gitexec.RemoteURL` in `gitrepo`):** the only call site was `pushdestination.go`. It now uses `ConfiguredRemoteURL`. The other `RemoteURL` caller, `hostgate.go:144`, keeps the git fallback, as the review asked.
- **F1 (pinned method list):** `resolvePushDestination` calls `r.runChecked` directly in its body, so re-adding it to `gitrepoPinnedRunBoundMethods` is consistent with the guard's rule.
- **F2 (`readConfigFile` callers):** all three, `worktrees.go:346`, `config.go:247` and `config.go:321`, use `parse.lines`. `parseConfig` and `errConfigWhitespace` have no other references, including in tests. The tab row of `config_git_test.go` still holds, because `readFile` returns `ErrConfigUnsupported` on `readsApart`.
- **F5 (`TestRemoteURL_MatchesGit` rows):** the two rows that want a refusal are `AnUnconfiguredNameIsNoRemote` and `ARemoteOnlyTheGlobalConfigSetsIsNoRemote`. Both get git's own refusal through the fallback.
- **F5 (`doc.go` `RemoteURL` doc):** it is the one stale item, reported above as the first LOW.

**Tool calls (2)**
1. `grep` over the `gitexec` and `dotgit` docs, `overview.md`, the research study, `hostgate.go` and the tests, plus `readConfigFile` and `gitexec.RemoteURL` call sites. My context did not hold the docs or the remaining callers.
2. `sed` of `gitexec/doc.go`, `hostgate.go` and `dotgit/doc.go`. I needed their exact text, which my context lacked.

I created no throwaway repositories.
