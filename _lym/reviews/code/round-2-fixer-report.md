---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The split is made as proposed, but RemoteURL calls an unexported readRemoteURL with git allowed instead of staying on the in-process-only read. Only ConfiguredRemoteURL passes git not allowed. Without this, RemoteURL would fall back to `git remote get-url` whenever the system config file's place was not yet named, which is a new git process on the host-gate path. Also readConfigInProcess takes the same gitAllowed flag, since readConfig needs its `git var` allowed."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Round 2 fixer-report

## What changed

- **F1** (commits 46a21ae10, 7b46ba020): `internal/gitexec/repoconfig.go`
  - `configFor` takes `gitAllowed`.
    With it unset, a miss reads through the new `readConfigInProcess` and returns its error, never falling back to `git config --list`.
  - `readConfig` calls `readConfigInProcess(..., true)` and falls back to `listConfig` as before.
  - `configSources` takes `gitAllowed`.
    With it unset, it uses the system file only if an earlier `git var` already named it, and fails otherwise.
  - `sync.OnceValues` `systemConfigFile` is replaced by a mutex-guarded `systemConfigPlace` with `ask` (runs `git var` once, keeps the answer or failure) and `known` (starts no git).
  - `internal/gitexec/remoteurl.go`: `ConfiguredRemoteURL` calls `readRemoteURL(..., false)`.
    `RemoteURL` calls `readRemoteURL(..., true)` and keeps its git fallback for `ErrRemoteURLNeedsGit`.
  - `internal/gitexec/doc.go` states that `ConfiguredRemoteURL` starts no git and fails while only git has named the system config file.
  - New `TestConfiguredRemoteURL_StartsNoGit` in `internal/gitexec/remoteurl_test.go`.
    It sets `GIT_CONFIG_COUNT=0`; `RemoteURL` still answers, `ConfiguredRemoteURL` refuses with `ErrRemoteURLNeedsGit`.
    No existing test covered the boundary, so it is a new test.
- **F3** (commit 631820cc5): the process-wide `configFileParses` and `parsedConfigFile` are gone.
  - `internal/dotgit/configparse.go`: `configParseCache` and `readConfigFile(path, cache)`; no stat stamp, and the `sync` import is dropped.
  - `internal/dotgit/config.go`: `ListConfig` makes one cache for both readers and `readRepositoryFormat`.
  - `internal/dotgit/worktrees.go`: `readRepositoryConfig` passes a fresh cache.
  - Docs of `configparse.go`, `ListConfig` and `internal/gitexec/doc.go` say the parse is kept for one call.
  - `_lym/landing/summary.md`: the What-changes lines on the cross-call keep are removed, and the Design-decisions bullet states the one-call keep and gitexec's per-directory keep under file stamps.
- **F4**: `_lym/landing/summary.md` Result section says the before figures are recorded baselines other landings may have moved, not a merge-base run, and that the excess over the study's 10,807 lookups has baseline drift as its possible cause, which the run cannot show.
  `lym loom validate-description` passes.
  `summary.md` sits under `_lym`, so it is edited but not committed.

## Red-check

`TestConfiguredRemoteURL_StartsNoGit`: with `ConfiguredRemoteURL` passing git allowed, `lym gate test --tier 1 ./internal/gitexec -- -run TestConfiguredRemoteURL_StartsNoGit` ran and failed with
`ConfiguredRemoteURL() = "https://example.org/a.git", <nil>; want ErrRemoteURLNeedsGit`.
The break was restored and `git diff` shows only the intended change.
`lym gate test --tier 1 ./internal/gitexec ./internal/dotgit` passes 197 tests, and `lym gate test --guards ./internal/gitexec ./internal/dotgit` passes.
The comment lint passes against the merge base.

## Self-check

- fix-code-consistency, LOW: `internal/gitexec/doc.go` said `ConfiguredRemoteURL` fails only where `RemoteURL` runs git, which the system-file case breaks. Fixed (commit 7b46ba020).
- fix-proposal, LOW: the first push in a process that has not yet named the system config file takes the git fallback, one process the old read did not cost. Disputed, ground every fix worse: the only change that removes it lets `ConfiguredRemoteURL` start git outside gitrepo's runners, which is F1's premise.
- fix-code-correctness: no findings. It noted that the new test does not reach the `known()` branch; that is a single branch, which the test economy rule leaves untested.

## Disputed

- Self-check finding from fix-proposal (LOW), ground `every fix worse`.
  Rebuttal: the bounded first-call cost follows from F1's boundary, since reading the system file's place needs `git var`, which only a runner or `readConfig` may start.
  Evidence: `internal/gitexec/repoconfig.go` `systemConfigPlace.known` and `configSources`; `internal/gitrepo/pushdestination.go:94` calls `ConfiguredRemoteURL` outside gitrepo's runners.

## Deferred

Nothing deferred.

## Rulings

No ruling reached this round beyond those the review quotes for F3 and F4, which are carried out as F3 and F4 above.
