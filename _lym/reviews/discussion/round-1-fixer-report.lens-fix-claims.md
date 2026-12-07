```yaml
lens: fix-claims
outcome: reported
```

Lens: fix-claims. I checked every claim the fix added about the code against HEAD. Most hold; two are inexact.

**Claims that hold:**
- **D3:** `JUnitResults` is the only one of these flags on the wire (`internal/farmwire/runmessages.go:130`). `VSTest`, `ResultsFile` and `JUnitResults` are `RunFacts` fields set in `internal/gatecli/farmroute.go:161-163`, and `RunBar` holds the three counter bars (`internal/farmcore/placement.go:115-120`).
- **D5:** the callers of `ParseMintedCSharpID` are in `internal/planparser/targetdirs.go` and `internal/planglyph/resign.go`.
- **D6:** `farmWheelDir` is the hub's old fetch root (`internal/gatecli/farm.go:379`). `SharedCaches` is a test option (`internal/farmserve/serve.go:86`).
- **D10, build:** `buildsFirst` reads only `SharedBuild` (`internal/gatecli/build.go:120`). `checkoutRoot` replaces `request.root` (`internal/gatecli/run.go:141`). `redfirstpython.go` never mentions or skips a build, so Python red-first does run its build today.
- **D10, test-side rule:** `isTestSide` matches the stated rule: a test file, `conftest.py`, or a file under a `dir_suffixes` directory.
- **D13:** `WheelVersion` folds a CPython tag into `Version`.
- **D14:** `settings(root string)` gets the cache root alone. Per the `markUsed` comment, `markUsed` runs while the run's slots are held. A kept build is laid out with `copyTree` (`internal/farmserve/buildstore.go:49`). The farm build key is set only when `gate.build` has a command (`internal/gatecli/farmattempt.go:267-269`).
- **Support log:** "twenty design and consistency findings" matches F2–F21.

**Findings:**
- **LOW, support-log Round 1, F8 bullet:** "a `dir_suffixes` entry makes every file there a test file" overstates the rule. `internal/langtable/langtable.go:387` says "a source file of the language under such a directory is a test file". Only source files count, not every file.
- **LOW, D10:** "a worktree that holds none leaves the run no JUnit file" is an unverified tool claim. Without `node_modules`, `npx vitest` may try to fetch vitest rather than fail, and no doc or observation was cited. The run fails either way, so the sentence would be safe if it said only that the run fails or judges nothing.

Tool calls:
1. Grepped `internal/gatecli/redfirstpython.go` for build handling, `internal/farmserve` for the kept-build layout, and gatecli for `BuildKey`. My context did not show whether red-first skips the build or how kept builds are copied.
2. Read `internal/gatecli/run.go:128-146` and the build-key origin in `internal/gatecli/farmattempt.go`, to confirm the `checkoutRoot` claim and when farm build keys are set.

I created no throwaway repositories.
