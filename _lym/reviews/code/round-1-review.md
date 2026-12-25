---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    location: internal/cliwire/doc.go:25
    summary: "The package doc still states the old rule, that hubgeom and standalonegeom remain the only Geometry-struct constructors, while the changed rule lists other production builders."
    fix: "In internal/cliwire/doc.go, replace the line `internal/hubgeom and internal/standalonegeom remain the only Geometry-struct constructors.` with a sentence that holds for this package's callers, such as `internal/hubgeom and internal/standalonegeom build the Geometry of a run from them.` Make no claim that they are the only constructors."
    origin: lens:code-affected-set
  - id: F2
    severity: MEDIUM
    class: consistency
    location: pattern/PATTERN-cwd-resolution.md:35
    summary: "The new sentence says the three engines take a Location and resolve no cwd, but fabricengine calls lymcwd.Resolve on a cwd in Unwire and in the clone's readPrime."
    fix: "In pattern/PATTERN-cwd-resolution.md, section Told geometry, drop `, and resolve no cwd` from the sentence that opens the list. End the loomengine and ideengine bullets' claim there, and extend the fabricengine bullet: it alone also calls `lymcwd.Resolve`, in `Unwire` on the cwd its verb hands it and in the clone's read of the prime it just made. Change no code: internal/fabricengine/unwire.go:25 and internal/fabricengine/cloneflow.go:299 are the two calls."
    origin: handler
  - id: F3
    severity: LOW
    class: scope
    location: pattern/PATTERN-cwd-resolution.md:50
    summary: "The list of production code that builds a Geometry outside the two geometry packages leaves out reedengine's EndSessionByName."
    fix: "Add a bullet to the list in section Constructors of pattern/PATTERN-cwd-resolution.md: `reedengine`'s `EndSessionByName` builds its own with the socket key alone, since the worktree it ends a session for is gone. The site is internal/reedengine/overlay.go:299."
    origin: lens:code-scope
  - id: F4
    severity: LOW
    class: consistency
    location: pattern/PATTERN-fabric-core.md:94
    summary: "The new text calls the two fabric.yaml tables the one exception to the ban on narrow engine tests, but snapshotread_reftable_test.go and spawn_test.go are narrow tests of one helper too."
    fix: "In pattern/PATTERN-fabric-core.md, section Tests, replace `The one exception is` with a list of three exceptions. Keep the `fabric.yaml` one as written. Add `snapshotread_reftable_test.go`, which holds the snapshot reader's ref reads over a repository whose refs are not files, and `spawn_test.go`, which holds that a test binary forks no detached pusher. Neither rule sits in the core, which runs no git and starts no process. Delete or move no test."
    origin: handler
  - id: F5
    severity: LOW
    class: consistency
    location: pattern/PATTERN-single-repo-hub.md:76
    summary: "The rule now says a one-repository hub adds one lifecycle branch, PrimaryWeftBranch, and that push differs only by the namespace, but the board push also branches on the layout to refuse an unseeded board."
    fix: "In pattern/PATTERN-single-repo-hub.md, section The pair lifecycle runs the two-repository paths, name the second branch: the push of the board refuses a board with no upstream in a one-repository records store, through `refuseUnseededBoard` in internal/fabricengine/pushclassified.go and `UnseededBoardRefusal` in internal/fabriccore/pushside.go, since such a push would seed origin with no lease. Change `one lifecycle branch` to two, and add the board push to the Rule line's `differing only by` clause."
    origin: handler
  - id: F6
    severity: LOW
    class: scope
    location: pattern/PATTERN-test-isolation.md:263
    summary: "The list of kit assertions beyond a kit's own setup reads as complete but misses formkit.Find, testmain.KillPushersOnCleanup, farmkit's checks and tmuxrec's check that a call reached the replay."
    fix: "In pattern/PATTERN-test-isolation.md, section Enforcement, add to the list: `formkit`'s `Find`, which fails when the page under test holds no matching form; `testmain`'s `KillPushersOnCleanup`, which fails when a pusher outlives its kill; and `farmkit`'s failures when the listener's `Run` ends with an error, and when `Receive` or `OutcomeOf` waits past its bound. Extend the stand-in bullet with `tmuxrec`'s failure when no call reached the replay. The sites are internal/testkit/formkit/formkit.go:82, internal/testkit/testmain/pushers.go:44, lymnet/testkit/farmkit/farmkit.go:101, lymnet/testkit/farmkit/receive.go:34, lymnet/testkit/farmkit/releases.go:124 and internal/testkit/tmuxrec/session.go:237."
    origin: lens:code-scope
  - id: F7
    severity: LOW
    class: consistency
    location: pattern/PATTERN-config-layers.md:11
    summary: "The changed sentence says callers take their config from Load or LoadOrTemplate bar three named readers, but hubreconcile takes claude.account_letters from configengine.TopLevelValue and judges a rename by it."
    fix: "In pattern/PATTERN-config-layers.md, add a bullet to section Strictness: `hubreconcile` reads the hub's `claude.account_letters` from the default layer alone through `configengine.TopLevelValue`, to judge a rename of an older build's account number. Name `hubreconcile`'s read in the two `bar`/`except` lists that name `runprofile` and `modelspec`. The site is `hubAccountLetters` in internal/hubreconcile/accountletters.go:35."
    origin: handler
---

The code changes are sound, and every listed place is addressed.
The findings are all about wording: some new exception lists say "the only" or "one" where the code holds more.

### [MEDIUM] cliwire's package doc still states the old constructor rule

**Location:** internal/cliwire/doc.go:25

**Issue:** The doc says "internal/hubgeom and internal/standalonegeom remain the only Geometry-struct constructors."
The changed rule lists `reportcli`, `fabriccli`, `loomcli` and others.
The goal asks for a rule's restatements to be corrected, and the diff corrected the same claim in `internal/burlerengine/doc.go`.

### [MEDIUM] fabricengine does resolve a cwd

**Location:** pattern/PATTERN-cwd-resolution.md:35

**Issue:** The new text says three engines "take a `*lymcwd.Location` instead, and resolve no cwd".
`fabricengine.Unwire(cwd, apply)` calls `lymcwd.Resolve(cwd)` at `internal/fabricengine/unwire.go:25`, on the cwd `internal/fabriccli/unwire.go:26` passes.
The clone's `readPrime` calls `lymcwd.Resolve(primeCwd)` at `internal/fabricengine/cloneflow.go:299`.
The claim holds for `loomengine` and `ideengine`.

### [LOW] The Geometry builder list leaves out reedengine

**Location:** pattern/PATTERN-cwd-resolution.md:50

**Issue:** `EndSessionByName` builds `Geometry{SocketKey: socketKey}` at `internal/reedengine/overlay.go:299`.
The list is worded as the full set of production exceptions, and no bullet covers it.
Both the affected-set and the scope lens found this.

### [LOW] fabricengine holds more narrow tests than the one exception names

**Location:** pattern/PATTERN-fabric-core.md:94

**Issue:** `snapshotread_reftable_test.go` drives the snapshot reader's ref reads through `NewSnapshotReaderForTest`, a test-only export.
`spawn_test.go` pins one refusal of `SpawnDetachedPush`.
Neither is a broad flow over the exported API, and neither concerns `fabric.yaml`.

### [LOW] The board push branches on the layout too

**Location:** pattern/PATTERN-single-repo-hub.md:76

**Issue:** `refuseUnseededBoard` returns at once for the zero namespace and otherwise reads the facts of a refusal.
`UnseededBoardRefusal` then refuses the push, for a one-repository hub alone.
The rule's text covers push and says the layouts differ there only by the namespace they are handed.

### [LOW] The kit assertion list is incomplete

**Location:** pattern/PATTERN-test-isolation.md:263

**Issue:** The old text named two exceptions, and the new list reads as complete.
`formkit.Find` judges the page under test, `KillPushersOnCleanup` and `farmkit` judge how a process or call ended,
and `tmuxrec` also fails when no call was answered, which the stand-in bullet does not cover.
Both the affected-set and the scope lens found this.

### [LOW] A config read outside the named exceptions

**Location:** pattern/PATTERN-config-layers.md:11

**Issue:** `hubAccountLetters` reads `claude.account_letters` through `TopLevelValue` and returns the list the walk judges a rename by.
It is neither a load, the per-task lookup nor a read of which layer holds a value.
The other `StackLayers` callers match the new text: `modelspec`, `runprofile`, `batcher`, `dobbyengine` and `reviewbudget`.

## Rejected

- `internal/fabricengine/doc.go:15` states the destruction rule with no exceptions (affected-set lens F2): false. The same section names the two git exceptions and says another file may remove fabric's own bookkeeping, scratch or generated files, or a directory it has just emptied. The header of `destroy.go` describes that file's own contents.
- The PR-Review comment in four recipes is unrequested scope (scope lens finding 3): the edits remove the same stale sentence the goal names in the testdata copy, touch comments only, and match what `ResolvePullRequest` reads.
- `docs/overview.md:3298` calls the two geometry packages the constructors that tell the stack its geometry (affected-set lens F1, second part): it describes the two entry modes and makes no claim that nothing else builds a `Geometry`.
- No test covers that the action runner leaves its record: the case neither broke before nor guards something critical, and the prune in `runproc.List` is the existing path for every self-registered process.
- `CheckReviewRound` might refuse differently after the shared parse: it does not. `parseVerdict` does not normalise, the check order is unchanged, and the old second decode's message was unreachable.
- The farm server's peer service mode listens on and dials TCP in `lymnet/farmserve/peerservice.go`, against the new gate-farm text: that is the peer service process, behind test-only flags, not the server the sentence covers.
