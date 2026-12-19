All blocking findings in the report are fixed; `lym loom validate-plan --lens-review` answers `ok: true` with informational findings only. None left.

## Fixed

- `uses-later-target` (card 3): dropped `internal/landingshed/doc.go` from `Uses`; card 4 edits it.
- `redundant-package-target`, `path-missing`, `glyph-not-found` (cards 20-23): dropped the `<pkg>_test#` self glyph and the `builderbudget_test.go` file bullet under `Create`. Kept `<pkg>#` and the `plan:<pkg>_test#` handles; the Intent still names the file.
- `redundant-file-target` (card 14): dropped the `Delete` of `hubtemplates_integration_test.go`, keeping the member glyphs; the Intent still says the file is deleted.
- `create-already-exists` (card 15): `claimSettlement` is already a type in `claim.go`, so the planned function is now `chooseClaimWrite`. **The name is my choice**: change it if you want another.
- `test-tier-unstated` (cards 2, 12, 13): added a `tier0` Intent line per file.
- `seam-test-unlisted` (cards 20, 23): listed the named seam tests under `Uses`.
- `doc-go-unlisted` (cards 13, 15, 17, 18): listed the package's `doc.go` under `Uses`; the later cut card of each package edits it.

## To check

- Cards 20-23 now name the external `<pkg>_test` files' deletions only in their Intent, since the `<pkg>_test#` self glyph does not resolve.
