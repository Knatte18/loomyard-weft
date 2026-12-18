## Goal

```markdown
## Change

Raise `github.com/Knatte18/tenter` in `go.mod` from v0.11.0 to v0.12.0 (tag on tenter commit 87867c1), with `go.sum`.

v0.12.0 carries:

- a private `/tmp` and a private home per tent start, each an empty tmpfs binding only what the grants and `read_only` entries name beneath it;
- the lym-agent fixture reading `~/.nuget/packages` read-only, with no host `NuGet.Config`,
  and NuGet's config and http-cache in the private home.

Adapt every lym call site and test the new tenter API or fixture changes break,
in `internal/shuttleengine` and wherever else the build names.
Remove any lym-side grant or workaround the private `/tmp` and home make needless, such as a `/tmp` grant for MSBuild's worker-node pipe.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-18): The bump waits for tenter to give a nested start a writable temp dir

Decision: Option C: change no code yet. The bump waits until tenter's lym-agent fixture gives a nested start a temp dir it may write and exec in. The orch asks ten:orch for it and holds this run until a tenter tag carries it; the run then bumps to that tag.

Rationale: Option A breaks lym gate test and card-verify from every tented session, which is how runs gate; option B leaves a host dir that persists between starts and that a session can plant in for later builds.

### Added after Discussion (parent, 2026-12-18): Bump to v0.13.0 instead of v0.12.0

Decision: Bump the tenter module to v0.13.0 (tag on 2109db8), which carries 389c7f4: a nested start with private.tmp gets its own temp dir under the outer private /tmp, with TMPDIR set to it.

Rationale: ten:orch tagged v0.13.0 for the nested-start temp dir the earlier decision waited on; v0.12.0 alone breaks nested starts.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - door-called-two-way (class consistency, severity MEDIUM, open in rounds 1)
  - outdated-policy-tmpdir-no-way-forward (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
