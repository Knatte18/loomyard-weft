# Gate fixer reply

## Fixed

Every wrapped comment line in the report, rewritten as whole sentences, in `fdd568d72` (`fix: break wrapped comment lines at sentence boundaries`):

- `internal/boardengine/runsettings.go`
- `internal/dobbyengine/reinterpret.go`
- `internal/hubreconcile/accountletters.go` (all of its reported places)
- `internal/hubreconcile/accountletters_integration_test.go` (file header)
- `internal/hubreconcile/doc.go`
- `internal/hubreconcile/walk.go` (both places)

With the comments fixed, `lym gate test --gate darn-write` got past the comment check and ran the tests.
The tier0 guard passed (167 of 167), and tier1 passed 2317 of 2318.

## Left: one tier1 failure the report did not reach

`internal/hubreconcile` `TestEnsure_RenamesLegacyAccountValuesToListedLetters`, at `accountletters_integration_test.go:137`, `assertClean(t, h.BoardDir())`:
after the second walk the board holds a modified `board.json` and untracked `.board-rendered.json`, `README.md`, `board-data.js`, `board.html` and `project-root.md`.

Cause, from the code: the entry carry (`carryMovedRunSettings` through `boardengine.RewriteEntrySettings`) is an ordinary board write.
It saves and renders, then leaves the commit to the detached board pusher (`spawnSync` in `boardCriticalSectionRollingBack`).
Under `go test` the pusher cannot start, since `selfexec.LymBinary` returns `ErrTestBinary`, and the write ignores that error.
So the assertion cannot pass as written.
The existing `TestEnsure_CarriesMovedRunSettingsOnTheBoard` does not assert a clean board after a carry.
The assertions after line 137 (the machine file and the orch mail) reported no failure.

I left it because each way to clear it changes the test's intended assertion or makes a choice the record does not make:

1. **Change the test.** D1 asks that the account rename be committed with the `run_settings` rename, which this shared board write already gives, so the test is what looks wrong.
   It could run `PusherSync` on the board before checking, as `internal/loomcli/parentpush_integration_test.go` does, and assert that the committed `board.json` holds `B` and `auto`.
   A clean-tree check after that sync can hardly fail, so this loosens line 137 and needs a `Loosened-Check:` trailer.
   Asserting instead that only `board.json` and the rendered files are dirty also loosens it, but still catches an uncommitted config file.
2. **Change the product.** The walk would commit the carry itself before it returns.
   That changes how the existing `run_settings` carry commits, which neither D1 nor the acceptance criterion asks for.

My recommendation is the first, with the dirty-set assertion.

The worktree is clean.
