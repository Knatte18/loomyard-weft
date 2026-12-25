# Make the pattern rules and the code agree at 18 places

At 18 places a rule in `pattern/` said one thing and the code did another.
Where the code was right, the rule now names the exception, as narrowly as the code uses it.
Where the rule was right, the code follows it.

## Code that changed

- **`PATTERN-child-processes`**: the runner of an action's script no longer removes its own process record.
  The next listing of the hub's processes prunes it once the runner is gone.
  Until then, an end can still reach what is left of the runner's process group through the record.
- **`PATTERN-sole-parsers`**: `CheckReviewRound` decoded the review frontmatter a second time.
  It and `ParseReview` now share one parse, `parseReviewHeader`, with the same checks and messages.
- **`PATTERN-test-speed`**: two guard tests lacked a marker.
  `TestFarmRunRoute` scans the whole repository, so it now names `darn-guards finalize` and leaves the task gates.
  `TestNetworkModule_ImportsKeepTheModuleAndItsLayersApart` scans `lymnet` alone.
  It therefore carries `//lym:watch` over that module and still runs at a task gate when a file there changes.

## Rules that changed

- **`PATTERN-config-layers`**: `modelspec` loads through `StackLayers`,
  and `batcher`, `dobbyengine` and `reviewbudget` read it for which layer holds a value.
  The three `assist_reviewer_fan` keys are open to the local layer.
- **`PATTERN-cwd-resolution`**: `fabricengine`, `loomengine` and `ideengine` take a `Location`.
  The production code that builds a `Geometry` outside the two geometry packages is listed.
  It is more than the two places first noticed.
- **`PATTERN-dobby-runs`**: the hold check of `lym adopt --no-orch` also starts a dobby alone.
- **`PATTERN-fabric-boundary`**: a file may itself remove four kinds of thing that hold nobody's work,
  such as its own temporary files. The guard's allowlist names the files.
- **`PATTERN-fabric-core`**: the two table tests over `fabric.yaml`'s values stay in the engine, since no core row reaches that code.
- **`PATTERN-gate-farm`**: the server's start probe binds a loopback port and closes it at once.
- **`PATTERN-language-table`**: `internal/hubview/server.go` is exempt for a content type key.
- **`PATTERN-reed-panes`**: the orch's launch types its own start lines.
- **`PATTERN-single-repo-hub`**: help text may name `refs/lym/`, and `PrimaryWeftBranch` is the one lifecycle branch.
- **`PATTERN-test-isolation`**: `farmstart`'s exemption covers the sshd container, and the kits' extra assertions are listed.
- **`PATTERN-tolerant-records`**: the report's read of a finished run's `verdict.yaml` ignores unknown keys, since other builds wrote it.

## Comments

- The two comments in `cmd/lym/configstrictness_test.go` state the membership rule in full.
- The comment on PR-Review in `tapestry-rows-before-motif.yaml` named settings that no longer decide whether a pull request opens.
  The arras, darn, sampler and hardener recipes held the same sentence, so it is corrected there too.
- The section Cwd Resolution Invariant of `docs/overview.md` agrees with `docs/shared-libs/lymcwd.md` and the rule, and is unchanged.

## Not run

The changed Go packages compile and pass `go vet`, except that `internal/loomengine`, where only a comment changed, was only built.
No test was run while writing the change.
No test covers that the action runner leaves its record behind.

## Merge danger

**Door:** two-way
**Blast radius:** actioncli
