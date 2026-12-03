# Fabric: colleague-branch slug fix, and broad flow tests in fabriccli and pairteardown

`fabric-slug-and-broad-tests` · Task · bug, enhancement, fabric, testkit

Depends on: [`fabric-branch-and-handle`](design-fabric-branch-and-handle.md), [`broad-tests-gatecli`](design-broad-tests-gatecli.md), [`broad-tests-loomcli`](design-broad-tests-loomcli.md)

Darn bundle of fabric work (operator, 2026-12-03: mix everything together for fewer runs).
Fix the slug bug first, then cut the tests of both packages.

# Part: fabric-colleague-branch-slug

### Seen (F11 of `fabric-branch-and-handle`'s code review, 2026-12-03)

`SlugOfBranch` reads any branch through its last slash as the slug, to recognise pairs made under another machine's prefix.
So a checked-out colleague branch whose last segment equals the slug, such as `knut/<slug>`, reads as the pair's own:
the pair's removal hands that branch's origin delete over, kept only while unlanded,
and leaves the slug's real own branches behind.

### Idea

`inspectPair` in `internal/fabricengine/remove.go` treats the warp branch as the pair's own
only when `pairBranchNames(t.cfg, slug)` holds it or its records branch exists locally or on origin,
and otherwise takes the own-branch path.

# Part: broad-tests-fabriccli

### Seen (2026-12-03)

`internal/fabricengine` replaced its 466 narrow tests with 24 broad flow tests (`42172d7c2`),
with its rules moved to table rows in `internal/fabriccore` at tier 0.
Its `tier1` package time fell from 155.3 s to a median of about 6 s on neve,
measured in `docs/research/speed/fabric-engine-redesign-2026-12.md`.
The package in this task's title is exempt from the gate's time budget in the hub's `gate.yaml` `package_budget_exempt`.

### Wanted

The package in this task's title gets the same cut, shaped like `broad-tests-gatecli` and `broad-tests-loomcli`,
following scribe:testing's Coverage rules, `PATTERN-test-speed`'s Test economy and `PATTERN-fabric-core`'s rule split:

- narrow tests over real processes or repositories become a few broad flow tests through the exported API;
- a rule that needs its corners tested moves into a pure part tested by table rows at tier 0;
- the package's `tier1` time is measured with `--host local`, three runs before and three after, with at most one rerun;
- the package's `package_budget_exempt` row is lowered or removed, reported to the orch, which edits it from the prime.

The same cut applies to `internal/pairteardown`.
