# gate: let the Finalize gate narrow to what a change reaches

A `finalize` key of scope `all` ran its tiers whole however small the change was,
apart from what `--diff`, `--tier0-base`, inert files or a Go `gate.tiers.<tier>.diff_only` tier narrowed.
A .NET hub paid its slow tier on a one-file change.

Closes #405

## What changes

- `gate.tiers.<tier>.diff_only` now works under the `dotnet`, `python` and `typescript` scopers, not only `go`.
  The tier runs over the test projects and classes, or the test files, that the diff from the parent merge base reaches.
- On the `finalize` key, a change wholly inside `gate.risk.low_paths` narrows every tier that would run whole,
  whether or not it sets `diff_only`.
- A change touching `gate.risk.high_paths` keeps `diff_only` tiers whole on every key of scope `all`,
  and stops Finalize from adding `--diff` or `--tier0-base`.
- `hubreconcile` flags hub `gate.yaml` values whose meaning grew: non-empty risk path lists,
  and `diff_only: true` under the `dotnet`, `python` or `typescript` scoper. It rewrites nothing.

A hub with neither `diff_only` nor risk paths set runs its landing as before.
A small change alone does not narrow a tier.

## Design decisions

- Under `dotnet`, a share that selects classes in more than one test project counts as a shared-type change.
  Its tiers stay whole and the call prints why.
  `python` and `typescript` have no such rule, because their import closure follows every import of the changed module.
- A narrowed tier whose share selects no test does not run.
  Under `dotnet`, `python` and `typescript`, a tier with `shared_build` still runs its build.
  There, a compile break is caught only by a tier that runs whole or has `shared_build`.
- A `--diff` call keeps the computed scope's rules:
  it applies no multi-project rule, and runs a tier without `shared_build` whole when no test is selected.
- A tier stays whole when the share falls back, the worktree has no parent branch, the command takes no targets,
  or the call passes `--no-carry`.

## To check by hand

- No landing on a real .NET hub was timed with the new narrowing.
- Shared-type changes, `narrowTiersByDir` in `internal/gatecli/scope.go`:
  confirm that the test project count is a good enough sign of a shared type.
  A shared type whose tests all sit in one project still narrows.
- Filtered-out .NET tiers, `dotnetShare` in `internal/gatecli/dotnetscope.go`:
  the share ignores a tier's `filter`, so a narrowed tier whose `filter` excludes every selected class still builds,
  then discovers no test and passes. The cost is one build, and it is accepted.
- Config key names in the added comments of `internal/gatecli/doc.go` and `internal/gatecli/scope.go`:
  `PATTERN-config-key-names` asks for full key paths,
  and the key-name enforcement test scans string literals only.

## Merge danger

**Door:** one-way
**Blast radius:** landing
