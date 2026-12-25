## Goal

```markdown
## Goal

Make the rules in `pattern/` and the code agree at the places listed below.
The doc check that landed as `c2fcc0054` found them by reading; none is confirmed.

## How

- Judge each one by the code on this branch and by what the rule is there to protect. Skip one that does not hold.
- Where the code is right, correct the rule: name the exception it needs, as narrowly as the code uses it, or drop the wording that is wrong.
- Where the rule is right, correct the code when the change is small.
  When it is large, leave both and name it in the change description.
- Never widen a rule beyond the code that stands today, and keep the rule's guard test in step with its text.
- Where a rule's text is restated, such as in `PATTERN.md` or a comment, correct that too.
- Correct the two stale comments, and check the overview section named last.

## Places

- `PATTERN-child-processes`, no process removes its own record: `internal/actioncli/cli.go` does.
- `PATTERN-config-layers`, callers load through `Load` or `LoadOrTemplate`:
  `internal/modelspec`, `reviewbudget`, `dobbyengine` and `batcher` also call `configengine.StackLayers`.
- `PATTERN-config-layers`, one reviewer fan key is open to the local layer:
  the `assist_reviewer_fan` keys appear to be open too.
- `PATTERN-cwd-resolution`, an engine never imports `internal/lymcwd`:
  `loomengine`, `fabricengine` and `ideengine` do.
- `PATTERN-cwd-resolution`, only `hubgeom` and `standalonegeom` build `Geometry` structs:
  `reportcli` and `fabriccli/clone.go` build them too.
- `PATTERN-dobby-runs`, `lym adopt --no-orch` has one step that starts a dobby alone:
  its hold check in `internal/adoptcli/holdcheck.go` does so too.
- `PATTERN-fabric-boundary`, only `destroy.go` in `fabricengine` uses destructive primitives, with two exceptions:
  other files there appear to remove their own temporary files and markers.
- `PATTERN-fabric-core`, the engine holds no narrow test:
  `internal/fabricengine` has `config_test.go` and `reinterpret_test.go`.
- `PATTERN-gate-farm`, the farm server opens no TCP port:
  `probeClosedPort` in `lymnet/farmserve/probe.go` binds a loopback port.
- `PATTERN-language-table`, the literal scan's exempt files hold a registry entry or implement a kind:
  `internal/hubview/server.go` is exempt and may do neither.
- `PATTERN-reed-panes`, the orch pane is typed into only via creel: `BeamUp` types its start lines there too.
- `PATTERN-single-repo-hub`, no other package spells `refs/lym/`: `internal/hardencli/cli.go` does, in help text.
- `PATTERN-single-repo-hub`, a one-repository hub adds no lifecycle branch:
  `fabricengine/cleanup.go` sets `OneRepository`, and `PrimaryWeftBranch` in `fabriccore/cleanup.go` branches on it.
- `PATTERN-sole-parsers`, `ParseReview` alone parses the review frontmatter: `CheckReviewRound` unmarshals it too.
- `PATTERN-test-isolation`, `farmstart`'s process exemption:
  its doc comment says it also runs `newuidmap`, `newgidmap` and `sshd`, which the exemption's wording does not cover.
- `PATTERN-test-isolation`, a kit asserts only on its own setup, with two exceptions:
  `fabrickit`'s `RequireWorktreeSeamWarning` and `stencilkit`'s edit-directive check assert more.
- `PATTERN-test-speed`, a whole-repository guard with no `//lym:watch` names its `//lym:only` keys:
  `TestFarmRunRoute` and `TestNetworkModule_ImportsKeepTheModuleAndItsLayersApart` carry neither marker.
- `PATTERN-tolerant-records`, agent-written contract files stay strict:
  `ParseArbiterAttemptDir` reads `verdict.yaml` ignoring unknown keys.

### Stale comments not changed

- The comments on `configStrictnessDegradingSet` and `configStrictnessStrictSet`
  in `cmd/lym/configstrictness_test.go` give a narrower membership rule than `PATTERN-config-layers` now states.
- `internal/loomrecipe/testdata/tapestry-rows-before-motif.yaml` still says PR-Review's off switch
  reads the parent's anchor and a board field.

### To check by hand

- `docs/overview.md`, section Cwd Resolution Invariant:
  that its statements about `lymcwd` agree with `docs/shared-libs/lymcwd.md` and `PATTERN-cwd-resolution`.

```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - cliwire-doc-only-geometry-constructors (class consistency, severity MEDIUM, open in rounds 1)
  - cwd-resolution-engines-resolve-no-cwd (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
