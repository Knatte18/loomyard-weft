# Correct the docs where they describe the code wrongly

A list of 209 claims that docs disagree with the code was checked, and the docs are corrected where they were wrong.
The fixes cover `README.md`, `docs/` and `pattern/`.
Some lists that go out of date are replaced by where to look them up.
No rule in `pattern/` is meant to change in force or reach.

`docs/logging-inventory.md`, a count of one day's trace logs, is deleted,
with its link in `docs/overview.md` and its row in `internal/lymcwd/enforcement_test.go`.

169 of the claims led to a doc change.
Of the other 40, 13 concern design text in `docs/design/gui/spec.md`,
and the rest were left because the code seems to break a rule, or the point was minor or not confirmed.

## Where the code seems to break a rule

Both the rule and the code are left as they are.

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

## Stale comments not changed

- The comments on `configStrictnessDegradingSet` and `configStrictnessStrictSet`
  in `cmd/lym/configstrictness_test.go` give a narrower membership rule than `PATTERN-config-layers` now states.
- `internal/loomrecipe/testdata/tapestry-rows-before-motif.yaml` still says PR-Review's off switch
  reads the parent's anchor and a board field.

## To check by hand

- `docs/overview.md`, section Cwd Resolution Invariant:
  that its statements about `lymcwd` agree with `docs/shared-libs/lymcwd.md` and `PATTERN-cwd-resolution`.

## Merge danger

**Door:** two-way
**Blast radius:** docs
