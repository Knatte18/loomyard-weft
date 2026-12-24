## Goal

```markdown
## What was seen

On 2026-12-23 the first task of the tenter hub, `study-sandlock`, stopped at Finalize with a landing escalate (halt 19:41Z).
The repository has a `go.mod` and no Go file, and the task's only change was one Markdown file under `docs/`.

- The hub's `finalize` gate key has scope `all`, so it ran `go vet ./... && go test -json ./...` over the whole tree.
- The output was `go: warning: "./..." matched no packages` and `no packages to vet`, with exit 1.
  lym counted 0 tests discovered and 0 failed, and read the exit code as a red gate.
- The earlier gate calls of the run passed, since their scope was the changed packages, which was empty.
- Finalize then started its merge fixer, which found nothing to fix and escalated.

So a new Go repository cannot land anything until it holds a Go package, and the run learns it at its last row.
`preflightGate` in `internal/loomcli/preflightgate.go` lets a hub with no declared tier through as a fresh hub with no tests yet.
A hub that declares its tiers before its first package gets no such treatment.

## Workaround

The tenter hub set `gate.inert_paths` to `["*.md"]`, so a change of Markdown alone runs no tier.
The run then landed.
A change of any other file in a repository with no Go package should still fail; that is not tried.

## Expected

- A gate call whose whole scope matches no package at all, because the repository holds none, runs no tier command and passes,
  with a line that says the tier had nothing to run.
- It stays red when packages exist and the command fails, or when a named target matches nothing.
  A change that removes the repository's last package must not pass silently either.
- Check whether the presets of the other languages have the same fault on a repository with no source yet.

The Python, TypeScript and Rust presets in `internal/langtable/languages.yaml` set `inert_paths` for documentation, and the Go preset does not.
Consider the same default for Go, except where a repository's tests read its Markdown.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - no-code-card-scope-unwritten-package-passes (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
