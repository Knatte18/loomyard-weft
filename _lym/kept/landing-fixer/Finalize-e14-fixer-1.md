verdict: fixed

## Parent changes

## Fixes

- eb5580381 — fixes `internal/lymcwd` `TestEnforcement/tree-scan`: the main commit 07a2b723b added the `//go:build ignore` account-directory trials under `docs/research/platform/account-dir-trials/`, whose `os.Getwd` calls tripped the scan; the directory joins the allowlist beside the Landlock trials, on the same grounds.
- 8a1cb295f — fixes `internal/fslink` `TestFslinkOnly_NoRawLinkCalls`: the same trials make raw `os.Symlink` and `os.Link` calls on a stand-in config directory; the directory joins `allowedLinkCalls` beside the Landlock trials. Tier 2 of both packages passes: 198 passed, 0 failed.
