## Goal

```markdown
Loomyard drops all tenting; a new tenter is designed in a repository of its own that knows nothing of Loomyard (operator, 2026-12-22).
This task removes what is left of it.

## Remove

- `internal/tenting`, with its agent and host git policies, and `lym tenter`.
- The host git policy and its requests in `internal/fabricengine`, `hostgit.go` and `hostgitrequest.go` included.
- Every check of whether lym runs inside a tent, in `internal/gitexec`, `internal/githubclient`, `internal/creelengine`, `cmd/lym` and every other package that imports `internal/tenting`.
- `internal/autorunfiles`, when nothing outside tenting uses it.
- The tenter module's lines in `go.mod` and `go.sum`.
- The passages on tents in docs, PATTERN entries, contracts, stencils and command help.

## Rules

- Delete; build nothing in its place. Each command keeps its behaviour outside a tent.
- Keep what protects without a tent, as `docs/research/llm-code-run-unconfined.md` lists it:
  `internal/gitexec`'s overrides of the hooks directory, `core.fsmonitor` and the programs a repository's config names;
  the worktree config layer's refusal of executable and sourced-file keys;
  `GOTOOLCHAIN=local` and `-mod=readonly`; and task worktrees opening in VS Code with no trust recorded.
- A hub whose Bolt checkout still holds `_tenter/` works, and lym ignores the directory. The run leaves `_tenter/` itself alone.
- Research records under `docs/research` and `docs/benchmarks`, and the design drawings, stay as they are.
- Add no test that something is gone.
- The removed code stays readable at the tag `before-tenting-removal`.

## Steps outside the run

After the landing the hub orch settles with the operator the removal of `_tenter/` from the Bolt checkout.

## Done when

The tree builds, its gates pass, and a search for `tenter`, `tented` and `tenting` finds only history, research records and the retired config keys.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - farmlisten-unreadable-peer-served (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
