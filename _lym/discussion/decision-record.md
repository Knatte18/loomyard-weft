## Goal

```markdown
Loomyard drops all tenting; a new tenter is designed in a repository of its own that knows nothing of Loomyard (operator, 2026-12-22).
This task removes the way out of a tent.

## Remove

- The git shim: `internal/gitshim` and `internal/gitshimcli`, with their commands.
- The strand broker, `internal/strandbroker`, and the requests a tented session sends through it to the host:
  the broker files of `internal/creelcli`, `internal/loomcli`, `internal/webstercli` and `internal/sandboxcli`, and the broker's use in `internal/gatecli/farm.go`.
- What `internal/tenting`, `internal/shuttleengine`, `internal/lymcwd`, `internal/lymdirs` and `cmd/lym` hold only for the shim or the broker.

## First

Check whether anything uses the broker without a tent or the shim, and keep that part.
Name in the change description what is kept and what uses it.

## Rules

- Delete; build nothing in its place. A command that took a tented branch and a plain one keeps the plain one, with unchanged behaviour outside a tent.
- Delete from `internal/tenting` only what this cut leaves unused. The rest goes later.
- In `internal/gatecli`, take only the broker's use in `farm.go`; the wrap around the gate tiers is another change's.
- Delete the tests, docs, PATTERN entries, contracts and stencil passages that describe the removed part. Add no test that something is gone.
- Research records under `docs/research` and `docs/benchmarks` stay as they are.
- Keep what protects without a tent, as `docs/research/llm-code-run-unconfined.md` lists it.
- The removed code stays readable at the tag `before-tenting-removal`.

## Done when

The tree builds, its gates pass, and no code or current doc names the shim or the removed part of the broker.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-22): Delete the host git with the shim and the broker

Decision: This run also deletes the host git code that nothing in production calls once the shim and the broker are gone: the hostgit, hostgitrequest, hostrecords, hostbolt, hostmerge, hostreset and tentrecords files of internal/fabricengine, internal/fabriccore/hostrun.go, the unreachable part of internal/gitrepo/ownbranch.go, their tests, and the check at session start that the host git policy is approved. Code in those files that an untented command still reaches stays, with unchanged behaviour. No temporary allowlist entries are added to the PATTERN-test-only-code guard. The rest of internal/tenting stays for the later tasks.

Rationale: All tenting leaves Loomyard, so the code has no later use, and leaving it needs about 100 temporary allowlist entries. The branch test-cut-landing-fabric changes some of these files; it resolves the conflicts by deleting them when it merges main.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
