```yaml
lens: existing-paths
outcome: reported
```

Lens existing-paths: I checked which code that already runs touches the state each decision changes.

**Findings**

- **MEDIUM, D7/D9 (Scope and Acceptance criteria): the record never says to regenerate `docs/benchmarks/test-redundancy.md`.**
  - That report has sections for both packages, `## internal/webstercli` and `## internal/websterengine`.
  - Its Kept list names webster tests, for example `TestWire_FrictionDirFillsBurlerAndWebster` at line 1448.
  - `PATTERN-test-speed` says a run of `cmd/testtiming -redundancy` with `-pkg` rewrites only its own packages' sections.
  - After the cut, the report names deleted tests and kept candidates that no longer exist.
  - Fix: add a step or a `Review:` criterion that rewrites the report sections of `websterengine`, `webstercli` and the new `webstercore` with `-pkg`.
  - If the parent prefers, the alternative is to state that the stale sections are accepted.
- **LOW, D2/D7 (`config_test.go`): a reflective seam test carries `//lym:seam internal/websterengine#Config`.**
  - The plan gate's `seam-test-unlisted` check (`internal/loomshed/seamtest.go`) reads these markers.
  - Folding or deleting that test, or moving `Config` fields into the core, has to keep the marker on whichever test now reflects over `Config`, or move it with them.
  - The record is silent on this. A note for the plan writer is enough.
- **LOW, D9 (figures for `webstercore`): the record asks for "before" figures for a package that does not exist on the merge base.**
  - It has no tier1 baseline either, and its tests are tier0 only, so it has no tier1 git calls.
  - Fix: state its before figures as none and its tier1 git calls as zero or not applicable, so the description doesn't invent a number.

**Paths traced**

- **D1/D2, rules moved into `webstercore`.**
  - `internal/testkit/shedfake` `WebsterSeams` builds `websterengine.RunDeps` with `MasterStarter`, `StrandStopper`, `AuditEngines`, `RefMatcher` and `Geometry`.
  - `internal/testkit/envkit` `WebsterRun` returns `RunResult`.
  - These survive, because the Constraints line keeps that exported API or changes those kits with it.
- **D3, `fakeGit` deleted.**
  - `shedfake` and `envkit` don't use `fakeGit`, which is test-only in `websterengine_test`. This survives.
  - Fixtures that leave `Geometry.Git` nil default to real git, per the `beginbatch_git` test. A tier0 test left on nil Git would spawn git.
  - D3 replaces every such test with a row or a tier1 flow, so this survives as long as no tier0 test keeps a nil Git. Review should check that.
- **D4/D8, rig and cap.**
  - `scankit.RequireFixtureBuilderCap` counts call sites, not runtime calls, and the cap is set after the cut. This survives.
- **D5/D6, flows.**
  - The gate's `card` key runs tier1 over packages that hold tier1 tests when a card edits a test file. This survives.
  - The new `webstercore` holds tier0 tests only.
- **D7, deleted tests.**
  - Their `//testtiming:keep` markers go with them. This survives.
  - `test-redundancy.md` breaks; see the MEDIUM finding.
- **D9, figures.**
  - The cost baseline is lowered at landing when a package beats it, and only raised through `lym gate baseline raise`. This survives.
  - `baseline-stale-branch` changes how a stale branch is judged against a baseline cut. That bears on the gate's judgement, not on the figures the description states. This survives.
- **D10, PATTERN entry.**
  - There is headroom: 13,470 bytes against a 15,564-byte line. This survives.
  - `PATTERN-leaf-packages` has no "(test)" marker, so review holds it. This survives.

**Calls made**

1. I grepped `gate.yaml` for webster entries, counted mentions in the redundancy report, and listed the test files carrying markers. My context had no view of config exemptions or markers.
2. I grepped the seam and guard markers and the `websterengine` uses in `shedfake` and `envkit`, plus references to webster tests outside the packages. My context lacked how the kits bind the exported API.
3. I grepped the webster sections of the redundancy report, `landingshed/parentmerge_test.go`, and where `seam-test-unlisted` lives. My context lacked how the report and the seam check reach these tests.
