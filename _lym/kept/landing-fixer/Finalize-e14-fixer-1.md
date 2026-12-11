verdict: fixed

## Parent changes

## Fixes

- 2a43823ad fixes the tier2 failure of `internal/shedadapters` outside any test ("can't write .../testlog.txt: file too large"): `fsizekit` set RLIMIT_FSIZE in the test process itself, so a flush of go test's action log inside the limited stretch failed with EFBIG and failed the package. The limit is now set only in a child of the test binary, which keeps no action log. Each of the four file-size-limit tests (shedadapters, sheddriver, shedarbiter, shedverbs) runs its limited operation in the child and makes the same assertions in the parent. Since they now spawn the child, the tests move to tier1 and run in parallel. Their three new spawning files get file entries in the `cmd/lym/hermeticenv_test.go` non-git allowlist. No assertion is loosened. Tier0 and tier1 over the touched packages and the full `--gate finalize` run (tier2 and tier4) pass.
- bb8185158 rewraps the new comments at sentence ends so `lym loom lint-comments --base 71a086ae8` passes; it changes comments only.
