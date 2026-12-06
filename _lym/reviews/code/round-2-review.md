---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: internal/farmlisten/run_test.go#TestRunToolchainAdmission
    summary: TestRunToolchainAdmission races the listener's hold of the farm. connectFarmHolding returns once greet's candidates answer arrives, but hub.serve calls hold only after greet returns, so askLease can reach the socket before h.held is set and is refused with "no farm is connected". The tier0 run of ./internal/farmlisten failed this way once (row ARunNamingNoToolchainGetsTheProvisionedOne, run_test.go:143), and passed 30 times when run alone.
    fix: "In TestRunToolchainAdmission in internal/farmlisten/run_test.go, wait until the listener holds the farm before asking for the lease. Between connectFarmHolding and askLease, poll farmlisten.ReadState(paths) on a short tick with a deadline, as the golang-testing rule allows when no signal exists, until the record's Farms names the machine \"septim\". hub.hold writes the record with Farms set before it returns (internal/farmlisten/accept.go, hold), so that record is the signal that the hold happened. Do not wait on the Provision frame instead: hub.provision returns without sending one when hub.update decides to update the farm, and whether update fires for the Hello's BuildID \"build-1\" is unverified. Unverified: that the poll removes every failure. Re-run the package's tier0 several times through lym gate test to check."
  - id: F2
    severity: BLOCKING
    class: design
    location: internal/farmlisten/uvlock_test.go#extrasLock
    summary: The uv.lock texts that extrasLock and lockWithOneWheel build are written by hand. So is the lock in TestArchiveRefusesAWheelWhoseSHA256IsNotTheLocks. A uv.lock is uv's output, which is outside the repository, and PATTERN-test-stand-ins lets a test stand in for an outside thing only with content recorded from the real thing, never written by hand. The recorded lock and its README follow that rule; these rows do not.
    fix: "In internal/farmlisten/uvlock_test.go, replace the hand-written locks with cuts of recorded uv.lock files. Name each file's source in internal/farmlisten/testdata/uvlock/README.md, as that file already does for tree-sitter-analyzer.uv.lock. For TestReachedWheels' extras row, cut a recorded lock again so that it keeps the project's own [package.optional-dependencies] and [package.dev-dependencies] tables. The README says the current cut dropped those tables from the same source commit. The new cut must also keep one edge that asks for an extra of a registry package (extra = [...]) and that package's unasked extra. Assert the same reached and unreached sets over the recorded names. For TestArchiveRefusesAWheelWhoseSHA256IsNotTheLocks, write the lock as a cut of a recorded one whose wheel URLs the test rewrites to the httptest server. The served bytes are only hashed, never interpreted, so they may stay as they are. Unverified: that the source repository is reachable to cut it again, and that any recorded lock holds a pyNM-tagged wheel (such as py38-none-any) for the rows APy38WheelFitsACPython312 and APy313WheelDoesNotFitACPython312. When none does, drop those two rows, since a case may not invent content. Unverified: that the replacement rows still fail once reachedPackages' extra or project branch, or pythonTagFits' pyNM branch, is broken."
prior:
  - id: F1
    status: resolved
    answer: TestReachedWheels' row TheProjectsGroupsAndAnAskedExtraAreReachedAndAnUnaskedExtraIsNot holds the extras rule. Breaking the project branch drops optional and devtool, breaking the default branch reaches unaskedpkg, and dropping the edge-extra enqueue drops askedpkg, so each failure fails the row. Its hand-written lock is raised as the new F2.
  - id: F2
    status: resolved
    answer: TestRunToolchainAdmission drives a Hello listing a held toolchain, checks that the relayed RunRequest keeps it, that an unnamed toolchain gets the provisioned one and that a third version is refused naming the provisioned version. Its race with the farm's hold is raised as the new F1.
  - id: F3
    status: resolved
    answer: removeItem's itemHeldWheels case returns a marker removal error other than fs.ErrNotExist before it touches item.parts.
  - id: F4
    status: resolved
    answer: pythonTagFits takes a pyNM tag through minorNoNewer, and TestReachedWheels holds py38 fitting and py313 not fitting on CPython 3.12. The fittingWheel doc comment and docs/python-hub.md name the tag.
  - id: F5
    status: resolved
    answer: docs/gate-farm.md, docs/python-hub.md, internal/lymdirs/dirs.go and the change description now say the gate call, or lym on this machine, fetches the wheels. That matches runFarmAttempt, worktreeTree.Dependencies and DependencySource.Archive.
  - id: F6
    status: resolved
    answer: The change description gives held/<normalized name>/<version>/<cpXY>, as farmwire.WheelHeldFile forms it.
---

### [BLOCKING] The toolchain admission test races the listener's hold of the farm

**Location:** internal/farmlisten/run_test.go#TestRunToolchainAdmission

**Issue:** `hub.serve` (internal/farmlisten/accept.go) calls `greet`, which reads the Hello and answers with the candidates. Only after `greet` returns does it call `hold`.
`connectFarmHolding` returns as soon as it has received that answer, and the test then calls `askLease` at once.
A lease that reaches `serveClient` before `hold` has set `h.held` is refused with `no farm is connected`.
My tier0 run of `./internal/farmlisten ./internal/farmserve ./internal/farmwire ./internal/langtable ./internal/gatecli` failed on this.
The failing row was `TestRunToolchainAdmission/ARunNamingNoToolchainGetsTheProvisionedOne`, at run_test.go:143: `RequestFarmLease() error = gateslot: the farm lease was refused: farmlisten: no farm is connected`.
The same test passed 30 times when run alone with `-count=30`, so the failure depends on load.
The repository's testing rules treat a test that passes only most of the time as a bug, and this one can fail any gate that runs the package.

### [BLOCKING] Hand-written uv.lock texts stand in for uv's output

**Location:** internal/farmlisten/uvlock_test.go#extrasLock

**Issue:** PATTERN-test-stand-ins allows a stand-in for something outside the repository only as a recording: "What it answers is recorded from the real thing, never written by hand", and a test "writes no new content into one."
A uv.lock is written by uv and parsed by farmlisten's `readUVLock`, so a test lock is a stand-in for uv's output.
`extrasLock`, `lockWithOneWheel` and `registryPackage` build lock text by hand, with an invented project, packages, wheel URLs and `sha256:00` hashes.
The lock in `TestArchiveRefusesAWheelWhoseSHA256IsNotTheLocks` is hand-written too.
The run's own recorded lock and its README follow the rule.
The change description's design decisions say that cases with no recording get no test, and the round-1 fixes broke that.
Round 1's F1 fix text asked for "a small inline uv.lock".
Where that text conflicts with the listed constraint, the constraint wins, so this round raises the conflict instead of accepting the inline lock.

## Focus verdicts

- `reachedPackages` and `TestReachedWheels`: the extras row holds both branches, as the prior F1 entry states. Its lock breaks the stand-in rule (F2).
- `serveClient`: the admission of a held toolchain, which keeps the named toolchain on the relayed request, and the refusal of a toolchain the farm lacks are both held by `TestRunToolchainAdmission`. The test is racy (F1).
- `removeItem`, `itemHeldWheels`: the listed wheels are removed only after the marker's `os.Remove` succeeds or reports `fs.ErrNotExist`. Not a defect.
- `pythonTagFits` and `fittingWheel`: a `pyNM` tag fits when its major is the target's and its minor is at most the target's. The doc comment says "no newer", which matches.
  docs/python-hub.md says "a `py3` or older `pyNM` wheel", and the code also fits the toolchain's own minor, such as `py312` on 3.12. That imprecision is below this incremental round's BLOCKING bar, so it is noted here and not raised.
- Wheel fetch and marker layout: docs/gate-farm.md ("This machine's gate call fetches them"), docs/python-hub.md, internal/lymdirs/dirs.go and the change description all match `runFarmAttempt` → `worktreeTree.Dependencies` → `DependencySource.Archive` → `holdWheels`. They also match `farmwire.WheelHeldFile`'s `held/<name>/<version>/<cpXY>`. Not a defect.
