```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fixer carried out (F1–F5, F7–F9; F6 was fixed differently).

**1. MEDIUM. `docs/gate-farm.md`, finalize paragraph (F7): "So does a run that cannot be sent to any farm, except one whose restore failed or whose dependency files cannot be read."**
The sentence is false for Python, TypeScript and Rust hubs.
- An unreadable or unparsable `uv.lock`, `package-lock.json` or `Cargo.lock` is caught by `LocalCause` (`lymnet/farmcaller/dependencies.go:91-104`; `lymnet/farmcaller/cargolock.go:63-68`).
- That makes `farmBar` return the cause (`internal/gatecli/farmroute.go:85`), so the run goes on this machine without reaching `placeTier` or `placeUnsendable`, finalize and pinned calls included.
- `internal/gatecli/farmdoc.go:104-105` still says so.
- The refusal covers only reads that fail after the bar, such as a .NET assets or lock file, or a Go `go.sum`.
- The .NET paragraph's new "The same calls are refused when a lock or assets file of the worktree cannot be read" is right in its .NET context.

**2. LOW. `lymnet/farmcaller/nugetrestore.go`, `restoreProject` and `stampRestoreResult` (F2 as proposed): misplaced output is detected only when no assets file exists beside the project.**
- Take a project that was restored normally and then switched to `UseArtifactsOutput`, with no lock file. Its old `obj/project.assets.json` is still there.
- After a later edit to the project file, `dotnet restore` exits 0 and writes under `artifacts/`.
- `stampRestoreResult` finds the old file and gives it the project's time. `hasCurrentRestore` then accepts it, and `worktreePackages` sends the old package list, without `ErrRestoreElsewhere`.
- The code before this fix stamped the same file, so this is not a regression, but F2's premise stays open for that case.
- I read this from the code and did not run it.

I found nothing wrong with the proposals of F1, F3 (the code change), F4, F5, F8 or F9.

Tool calls:
- `grep`/`ls` on `lymnet/farmcaller` for the cargo kind's file: my context did not show how Rust reads its lock.
- `grep` for functions and errors in `cargolock.go`: needed to see which errors a Rust worktree read gives.
- `grep -A16` on cargo's `localCause` and `worktreeDependencies`: needed to see whether an unreadable `Cargo.lock` is barred before `placeTier`.
