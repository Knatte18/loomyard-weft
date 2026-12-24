# Pass a gate tier with nothing to run in a repository with no code

On a repository with a `go.mod` and no Go file, a gate key of scope `all` ran `go vet ./...`,
which exits 1 when no package matches, so a first change that holds only documents could not land.
A tier whose command takes targets now runs no command and no shared build in such a repository.
It passes with a line such as `gate test: the repository holds no go code (.go), so tier0 has nothing to run`.

The tiers still run, and fail where the runner does, in these cases:

- The change removes the last code file:
  the check reads the commit the change starts from as well as the working tree, untracked files included.
- The call names explicit targets, or its key has scope `marked`.
- The tier's command takes no targets, since it may test something other than the language's code.
- The files or the starting commit cannot be read; a warning in the log then gives the cause.

## Design decisions

- **Every language, not only Go.**
  The runners the Python, TypeScript and Rust presets call also fail when they find no test or source,
  and those presets' `gate.inert_paths` hides that only for a change of documents.
  The check therefore reads the hub's row in `internal/langtable/languages.yaml`.
  The runners' behaviour is known from their documented exit codes, and none was run on an empty repository for this change.
- **New row fact `runner_extensions`.**
  It lists the other files a language's test runners run: `.js` and its variants for TypeScript, `.fs` and `.vb` for .NET.
  Without it, a TypeScript hub that holds only JavaScript tests would pass with nothing run.
- **No default `gate.inert_paths` for Go.**
  Go has no preset to carry one, and Go tests often read or embed Markdown.
  A repository with no code no longer needs it, and a hub can still set the key itself.

## Limits

- A repository whose only code files are ones its runner leaves out, such as Go files under `_examples`, still runs its tiers and fails.
- In a worktree with no parent branch, the starting commit is HEAD, so a removal that is already committed is not seen.
- A repository that holds code but no test behaves as before.

## Tests

The new cases are rows in `TestPlanTierRuns`, a step in `TestGateTest_ScopeFlows`
and a check in `TestShipped_FilesFactsFeedTheSitesThatReadEveryRow`.
The carry flow in `TestGateTest_LiveFlowsOverOneHub` now commits a Go file first,
because its repository held none and its tier would have had nothing to run.

## Merge danger

**Door:** two-way
**Blast radius:** gate
