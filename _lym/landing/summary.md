# Pass test tiers in a repository that holds no code yet

A new repository could not land a documentation change before it held code:
with a `go.mod` and no Go file, `go vet ./...` exits 1 because no package matches, and `lym gate test` read that as a failure.

`lym gate test` now runs nothing for a tier whose command takes targets when the repository holds no code of the hub's language.
The tier passes, runs no shared build, and prints a line saying it has nothing to run.
This includes a tier with `carry: false`.

## Design decisions

- A code file is one with a source or runner extension of the language row, outside the row's fixture and tool directories.
  The new `runner_extensions` row fact names the other files a test runner runs: JavaScript for `typescript`, F# and Visual Basic for `dotnet`.
- Both the working tree, untracked files included, and the commit the change starts from must hold no code.
  A change that removes the last package therefore still runs its tiers, and fails where the runner does.
  The exception is a worktree with no parent branch and no `--base`, where the change starts at HEAD:
  there an already committed removal is not seen, and the tiers pass without running.
- Explicit targets, a `marked` scope, a `--card` scope that names packages and a command that takes no targets run as before.
- The check is shared by the language rows that have source extensions, so no language preset needs its own fix.
- The Go preset gets no documentation default for `gate.inert_paths`:
  a Go repository's tests may read its Markdown, and the empty repository passes without it.

The cases where a tier passes although its runner would have found tests, or still runs although it has none,
are listed under "A repository with no code" in `internal/gatecli/doc.go`.

## To check by hand

- In a repository with no code under a language other than `go`, a `--card` call can pass
  although the source its card names was never written (`withoutCode` in `internal/gatecli/nocode.go`).
  A card scope names packages only under `go`, where the call still runs them.
- How `pytest`, `vitest` and `cargo nextest` behave in an empty repository was not run.
  The new check skips the command before any of them starts.

## Merge danger

**Door:** two-way
**Blast radius:** gate
