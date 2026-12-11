# Gate fix reply

Fixed `TestFslinkOnly_NoRawLinkCalls`: `internal/shedadapters/circling.go:213` calls `os.Link` to publish the circling decision's complete temp file under its name and refuse a name already taken.
The decision record names this `os.Link` no-replace publish as the fix, and fslink makes only symbolic links and junctions, which cannot publish a file whole and exclusively.
So the call stays, and `allowedLinkCalls` in `internal/fslink/linkcalls_enforcement_test.go` gains the entry `internal/shedadapters/circling.go:os.Link` with that reason.
Commit: `fix: allow the circling decision's hard-link publish in the link-call guard`.

`lym gate test --gate darn-write` passes after the commit: tier1 4669 passed, guard tier0 203 passed, none failed.
No failure left; the worktree is clean.
