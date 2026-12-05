Fixed both failures; `lym gate test --gate darn-write` now passes (tier1 and guard tier0 green).

- `fslink.TestFslinkOnly_NoRawLinkCalls`: the new `docs/research/platform/account-dir-trials/` binaries call `os.Symlink` and `os.Link`.
  They are `//go:build ignore` research programs, so I added a directory entry to `allowedLinkCalls`, matching the existing `landlock-trials/` entry.
- `lymcwd.TestEnforcement/tree-scan`: the same binaries call `os.Getwd` to take their scratch directory.
  I added a directory entry to `enforcementAllowlist`, matching the existing `landlock-trials/` entry.

Both changes are in one commit, `fix: allowlist the account-directory trial binaries in the link and cwd guards`.
No product code changed.
