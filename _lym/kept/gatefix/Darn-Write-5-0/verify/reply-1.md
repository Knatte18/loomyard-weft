Fixed all four listed failures in `tools/deploy/release_test.go`, committed as `fix: give the release signing tests a stamped commit`:

- `TestSignRelease/EmptyDirectoryWithNoConnectedFarm`
- `TestSignRelease/HeldReleaseSignsAboveItsSerial`
- `TestSignRelease/FarmNamingNoneSignsAtTheTime`
- `TestSignRelease/EmptyDirectorySignsAboveTheFarmsSerials`

Cause: these rows set neither `commit` nor `builtRevision`, so `signRelease`'s refusal of an unstamped `lym` stopped them before the behavior they test.
Each row now carries a matching stamped commit; no assertion changed.

Nothing left unfixed. `lym gate test ./tools/deploy` and `lym gate test --gate darn-write` both pass.
