---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Made the proposed split, and went one step past it: a handle that runs git through a wrapper skips the in-process read and asks git through its runner, since the review left unverified whether the wrapper gives git the same HOME and global config as the in-process read sees. gitrepo/gitrepo.go keeps the wrapper in `wrapped`, and `runChecked` routes through it, so the wrapper's environment is not known to match."
  - id: F2
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

Commits, in order:

- `aa76cfeb9` — F1, F5 (they share `internal/gitexec/remoteurl.go`).
  - `internal/gitexec/remoteurl.go`: added exported `ConfiguredRemoteURL`, which reads in process and starts no git, and exported `ErrRemoteURLNeedsGit` (renamed from `errRemoteURLNeedsGit`).
    `RemoteURL` is now `ConfiguredRemoteURL` plus the `runUnconfined` fallback on `ErrRemoteURLNeedsGit`.
    A global option other than one `--git-dir=` and a failed config read now return an error wrapping `ErrRemoteURLNeedsGit`, which keeps the old fall-through to git.
  - F5: `remoteURLFromConfig` returns an error wrapping `ErrRemoteURLNeedsGit` for a name no local or worktree entry configures, so git answers it from its legacy remote files or refuses it.
    The doc comments of `RemoteURL`, `ConfiguredRemoteURL` and `remoteURLFromConfig` say so.
  - `internal/gitrepo/pushdestination.go`: `resolvePushDestination` calls `gitexec.ConfiguredRemoteURL`, and on `ErrRemoteURLNeedsGit` runs `r.runChecked("remote", "get-url", "--push", ...)` with `strings.TrimSpace`.
    A wrapped handle (`r.wrapped != nil`) always runs `runChecked`.
  - `cmd/lym/gitrepoboundary_test.go`: `resolvePushDestination` is back in `gitrepoPinnedRunBoundMethods`.
- `429592a35` — F2.
  - `internal/dotgit/configparse.go`: `parseConfig` returns a `configFileParse{lines, readsApart}`.
    A whitespace byte other than a space between words of an unquoted value is kept and sets `readsApart`, where it returned `errConfigWhitespace`.
    A NUL byte sets `readsApart` too: git 2.53 accepts a NUL in a config file (`git config --list` and `git worktree list` both answered), so the parse no longer refuses it.
    `errConfigWhitespace` is removed.
    The parse cache keeps the flag with the lines.
  - `internal/dotgit/config.go`: `readFile` and `readRepositoryFormat` fail with `ErrConfigUnsupported` when `readsApart` is set, so `ListConfig` still leaves such a file to git.
  - `internal/dotgit/worktrees.go`: `readRepositoryConfig` ignores the flag, since it reads only `core.bare`, `core.ignorecase` and the extensions.
  - `internal/dotgit/worktrees_test.go`: a row of `TestListWorktrees` whose config holds `[alias]` with `lg = log<TAB>--oneline` and wants the listing to succeed.
- `2dbafbd13` — F1, F5, F2, from the self-check: `internal/gitexec/doc.go` names `ConfiguredRemoteURL`, the unconfigured-name fallback and `ErrRemoteURLNeedsGit`; the `ListConfig` doc in `internal/dotgit/config.go` names a file git accepts but its releases read differently.
- F6 — `_lym/landing/summary.md`, not committed, since it lives under `_lym`: `**Blast radius:** git`.
  The `What changes` bullet on `RemoteURL` also changed, to say git answers an unconfigured name and that `gitrepo`'s push destination uses `ConfiguredRemoteURL` with its own runner as the fallback.
  `lym loom validate-description` answers `ok: true`.

Gate: `lym gate test --guards` over `./internal/dotgit ./internal/gitexec ./internal/gitrepo ./cmd/lym` passed tier0, vet, the guards and tier1 guards before the first two commits;
the same call over `./internal/dotgit ./internal/gitexec` passed before the last.
`lym loom lint-comments` answers `ok: true`.

Red-check: the new `TestListWorktrees` row, run with `value()` restored to return an error for a tab between words, failed with `dotgit: read .../.git/config: ...`
(`lym gate test --tier 0 ./internal/dotgit -- -run TestListWorktrees`: 2 failed).
The second failure was the existing `ATabBetweenWordsIsLeftToGit` row of the config parity test, which still pins the deferral.
The code was restored and `git diff` was empty.
No test was added for F1 or F5: `TestRemoteURL_MatchesGit` holds the unconfigured-name rows, which want a refusal that git's own exit now gives, and the pinned-method guard in `cmd/lym` covers F1.
Those two were not red-checked, since they assert no new row or assertion.

## Self-check

- fix-code-consistency, LOW, `internal/gitexec/doc.go` stale for F1 and F5: fixed as proposed, in `2dbafbd13`.
- fix-code-consistency, LOW, `ListConfig` doc silent on a file git accepts but reads differently: fixed as proposed, in `2dbafbd13`.
- fix-code-correctness, LOW, an unconfigured bare name (and a URL passed as a remote) costs one extra `git remote get-url` in the host gate: fixed as proposed, as F5 asks; the cost is named here.
  A bare name reaches `configuredURL` for any argument with no `/`, `\` or `:`, and the answer stays the empty string.
- fix-proposal, LOW, same extra process for an unconfigured name: merged with the entry above.
- fix-code-correctness and fix-proposal, LOW, a NUL byte keeps its bytes in a value where git cuts the value at the NUL, so `core.bare = true<NUL>x` still fails `ParseConfigBool`, and a NUL in a key position or header still fails the parse: deferred; git's reading after a NUL in those places is unverified, the case is rare, and a sound change needs that behaviour read from git.
- fix-proposal, LOW, the wrapped-handle skip in F1 is beyond the review's change: recorded as `fixed-differently` for F1; a wrapped handle's push keeps its `git remote get-url` process.
- fix-code-correctness, no other finding; fix-proposal, no finding on F6.
- No fork returned without a report.

## Disputed

None.

## Deferred

The NUL-byte residual of the self-check: `value()` in `internal/dotgit/configparse.go` keeps the bytes after a NUL, where git cuts the value there, and a NUL in a key position or a section header still fails with `errConfigSyntax`.
What closes it: read from git what it makes of a NUL in each of those places, then stop the value at the NUL and let `readRepositoryConfig` skip the failing places.
It is a LOW self-check finding and reaches only a repository config holding a NUL byte.

## Rulings

None.
