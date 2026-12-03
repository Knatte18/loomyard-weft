```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I traced everything the removal of `Fabric.warpWorktreeDirty` touches outside the deleted lines. Nothing it touches is left wrong, so I have no findings.

Per change, the set found:
- **Removed method `Fabric.warpWorktreeDirty` (`internal/fabricengine/pull.go:168-177` at base): covered.**
  - Callers: none remain in production or test files. The repo-wide grep outside `.git`, `_lym`, `.lym` and `.scratch` turns it up only in `docs/research/loom/darn-writer-anatomy-2026-11-08/calls.tsv:28406,28428`. Those lines record old grep commands in a measurement log, not a doc that describes the method, so they need no edit.
  - The reachability guard `cmd/lym/testonlycode_linux_test.go` has no allowlist entry that names it. The guard fails on an allowlist entry that matches nothing (`pattern/PATTERN-test-only-code.md:29`), and none is left behind here.
  - Docs, specs, `PATTERN.md` and `pattern/` don't name it.
  - `go vet ./internal/fabricengine` is clean, so dropping the method leaves no unused import: `fmt` is still used throughout `pull.go`.
- **The helpers the method wrapped, `worktreeDirty` and `scopeTracked`: covered.**
  - `worktreeDirty` still has production callers at `remove.go:346`, `prune.go:143`, `warpclean.go:59`, `checkout.go:190` and `destroy.go:941`.
  - `scopeTracked` is still used at `prune.go:143`, `checkout.go:190`, `mergeguards.go:236`, `destroy.go:458,465,472`, `parenttips.go:378` and `pull.go:439`.
  - Neither becomes dead.
- **The removed doc comment's statement that untracked files are no reason to refuse a pull: covered.**
  - The surviving path keeps the tracked-only behaviour: `readWarpDirty` (`pull.go:436-444`) uses `scopeTracked`, and `untrackedMode` in `dirtiness.go:52-56` maps it to `UntrackedNone`.
  - The `scopeTracked` doc says it "considers only tracked files" (`dirtiness.go:23`).
  - `ErrWarpDirty`'s doc limits the refusal to "uncommitted tracked changes" that ResetHard discards (`pull.go:73-76`).
  - No comment anywhere states the opposite.
- **Repository rules:**
  - `PATTERN-test-only-code`: the removal is what the rule asks for (`pattern/PATTERN-test-only-code.md:7`). Covered.
  - Declared PATTERN changes: the directive declares none, so there is nothing to land.
  - Stencils: none touched, so "Stencil wording" doesn't apply.
- **Commit messages (c94f7d7c5):** no `Pattern-Departure:` trailer, and none is needed since the change follows the answer key's removal option. Whether a `Root-Cause:` trailer is required belongs to another lens and the handler.

Findings: none.

I created no throwaway repositories.

Tool calls:
1. One Bash call grepped `cmd/lym` and the docs, specs and pattern trees for the old name, and ran `go vet ./internal/fabricengine`. My context had neither the guard's allowlist contents nor a vet result for the edited package.
