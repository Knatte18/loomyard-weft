## Goal

```markdown
## Seen

`docs/research/test-git-call-sources.md`: `git config --list` and `git remote get-url`,
which the production git layer (`internal/gitexec`, `internal/gitrepo`) starts before the call it was asked for,
are 20 percent of all git processes in seven git-heavy test packages, on the fixture side and the code side alike.
They run in production too.

## What to build

The production git layer reads a remote's URL and a repository's config in process, through go-git or `internal/dotgit`,
and keeps a config read across the worktrees of one repository for the life of one call where that is safe.
Every write of config and every network call stays with git.
A read in process gives the same answer git does, including `include` and `includeIf` sections and the worktree's own config.

## Measure

State the result in git calls and processes of the seven packages from `lym gate report`'s `package_costs`, never in wall seconds.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - parse-cache-outlives-one-call (class design, severity MEDIUM, open in rounds 1, 2)
  - result-before-figures-are-baselines (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-7446e1 -->
- Ruled by arbiter on 2026-12-18, on finding F3, at round 1 at Code-Bouncer of run git-lookups-in-process: Keep the process-wide parse cache in internal/dotgit/configparse.go, guarded by the file's identity, size and mtime. gitexec keeps its config per directory, so one call reads one worktree. Only a parse kept across calls lets the worktrees of one repository share it, which is what the entry asks for. gitexec's per-directory store already crosses calls under the same stamp rule and its bound. The fixer adds that bound to the doc of dotgit's worktree listing (ListWorktrees or readRepositoryConfig): a config file rewritten in place within one tick of the file system's clock, at its old size, keeps the kept parse.
<!-- /lym:ruling arbiter-r1-7446e1 -->

<!-- lym:ruling arbiter-r1-993bd5 -->
- Ruled by arbiter on 2026-12-18, on finding F4, at round 1 at Code-Bouncer of run git-lookups-in-process: Accept each package's recorded baseline as the before figure, since no run agent can build the merge-base commit. The fixer restates the Result section of the landing summary so that it says: the before figures are recorded baselines, which other landings may have moved, and not a run of the merge-base code. It also explains why the cut of 11,325 processes exceeds the 10,807 lookups the study counted. Where the cause cannot be shown from the run, the section names baseline drift as the possible cause and claims no more.
<!-- /lym:ruling arbiter-r1-993bd5 -->

<!-- lym:ruling parent-ecc1c2 -->
- Ruled by parent on 2026-12-18, on finding F3: bound the parse cache to one call: pass a per-call cache into ListConfig and readRepositoryConfig instead of the package-level configFileParses map, as the board entry asks
<!-- /lym:ruling parent-ecc1c2 -->

<!-- lym:ruling parent-4b4527 -->
- Ruled by parent on 2026-12-18, on finding F4: keep the baselines as the before figures; the Result section says they are baselines other landings may have moved, which is why the cut exceeds the lookups the study counted
<!-- /lym:ruling parent-4b4527 -->
