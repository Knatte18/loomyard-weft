# Gate fix reply

## Fixed

- `internal/fslink.TestFslinkOnly_NoRawLinkCalls` (`PATTERN-lym-files`):
  `copyTree` in `internal/farmserve/buildstore.go` now creates a copied symlink through `fslink.CreateFileLink`,
  with its target kept verbatim, instead of calling `os.Symlink`.
  Committed as `fix: copy a kept build's symlinks through fslink`.

## Left

None.

## Checks

- `lym gate test ./internal/fslink ./internal/farmserve` passed.
- `lym gate test --gate darn-write` passed.
- `lym loom lint-comments --base f653c2ddb5ccc817be34909a7635cd3a5c99a3f7` reported ok.
