```yaml
lens: code-correctness
outcome: reported
```

**Lens code-correctness.** I ran a concrete case through every production function and branch the diff changes. All are correct; there are no findings.

| Function / branch | Case run | Result |
|---|---|---|
| `aheadwiring.go` `dependencyAwaitDeps.StuckCount` | an empty history gives 0; a matching stuck entry with Repeats=2 gives 3; a non-stuck entry adds nothing | correct, same as base |
| `dependencyAwaitDeps` landings (`LandingsOf`) | slugs `[a, missing]` gives `a` → its commits, `missing` → nil, as the base loop did | correct |
| `recordAheadAlignEntries` (`VerbRefusalText`) | `{"error":"x"}` gives `x`; `{"ok":true}` comes back trimmed; empty output gives `""` | correct |
| `writeThroughDeferredPush` (`RetriesDeferredWrite`) | attempt 1 deferred retries; attempt 4 of 4 deferred returns; attempt 1 not deferred returns. `!(d &amp;&amp; a&lt;n)` equals the base `a==n \|\| !d` | correct |
| `aheadDependencies` (`StandDependencies`) | an empty DependsOn gives an empty slice; pending holds the slug so it is not landed; otherwise it is landed | correct |
| `countsAsPlanned` (`PlannedCandidate`) | a note, or an entry with AheadOf, returns false. `RunStatusProducer` now runs before the kind check, but it is only a read of the status string and changes no result | correct |
| `aheadSnapshot` (`TopLevelPlanFiles`) | nil Files gives an empty map, as the base did | correct |
| `landingdeps.go` `TaskHead`, `FirstParent`, `HeadHoldsCommitsNotIn` ref names | `refs/heads/&lt;b&gt;`, `&lt;c&gt;^1` | correct |
| `TaskRemoteTip` (`TrackingTipRead`) | `ErrRefNotFound` gives `"", nil`; another error is kept; success gives the tip | correct |
| `HoldsCommit` (`HeldCommitRead`) | read error and the commit is gone: false, nil. Read error and the commit exists: error kept. No error: `CommitExists` is never called, so it stays lazy | correct |
| `UpstreamLacks` | `ErrNoUpstream` gives true, nil; `ErrRefNotFound` gives false, nil; another error gives false, err with no `IsAncestor` call; success gives `!onUpstream`, err | correct, same order as base |
| `pullRequestRecordCommitter` | a stop: `guardedCommit` returns false, a stop error, so Stopped and nil. A commit error gives Failed. `committed=false` gives nil. In a tent, `tented()` is asked only when committed. A push stop wins over owed | correct. `slug` is the local `seedSlug(l.WorktreeName)` at `landingdeps.go:592`, so the subject is unchanged |
| `rowEntry` (`RowEntryIndex`) | nil history gives 0; `[Weave, Finalize, Finalize]` gives 1 | correct |
| `parentLockDeps.PauseRequested` | read error gives false, err; not found gives false, nil; `PauseAfter == CurrentProducer` gives true | correct |
| `holdsParentLock` (`NextErrorReport`) | the same error twice warns once; success clears lastError and returns held; an error returns false | correct |
| `loopLockOwner` (`HoldsLockAsLoop`) | a read error warns and the closure is never asked (the zero rec is unused); not found or the teardown ID gives the calling process; a live loop gives `rec.Loop` | correct |
| `commitRunStatus` (`StatusWithKeptPathspec`, `RunCommitSubject`) | kept dir empty gives the status file only; a held file adds kept | correct |
| `failingTestsOf` (`FailedTests`) | a package-only failure is dropped; an ID without the package prefix stays whole | correct |
| `beamLandingRecordSeams` drop subject | byte-identical string | correct |
| `pawlwiring.go` `landingDobbyWorktree` | `RootDriven` error gives slug, err; not root-driven gives slug; root-driven with a `DriverOf` error gives `"", err` as in base; a driver gives the driver; no driver gives the prime | correct |
| `landingDobbyStartCommand` | an error gives `lym beam start &lt;slug&gt;`; the prime gives `root`; another worktree gives its name | correct |
| `pawlRecheck` (`LandRecheckLines`) | a refusal wins over WorkRemains; with no refusal and work, one line; `OwnedElsewhere` is computed eagerly but has no side effect | correct |
| `surfaceBeamUpWarnings`, `dropForkedAccounts` subject | no warnings gives `""` and returns | correct |
| `wiring.go` `statusCommitPathspec` | nothing present gives the status file only; the order matches base (reviews, durable, driver, settle, stop, usage, kept, PR) | correct |
| `planCommitPathspecWith` (`StagesImplementerDirectory`) | holds a file: tracked is not asked. A tracked error keeps the path | correct |
| `amendmentPathspec` (`StagesAmendmentRecord`) | stat ok gives rel; absent with a tracked error gives nil | correct |
| `finishesAsSketch` | both `recipeHasEngine` calls now run eagerly; both are pure reads with a tapestry fallback (`arm.go:393`) | correct |
| `sketchFinish` (`SketchRefusedNotice(slug, refusal.Error())`) | reached only when `errors.Is(refusal, ErrSketchRefused)`, so refusal is never nil (`wiring.go:259-268`) | correct |
| `NotifyParent`, `CommitWebster`, `CommitParts` and the other commit subjects | text identical to the base format strings | correct |
| `segmentBounces` (`ClassifyStatusRead`) | a not-exist error is Absent, so nil; another error is Failed, so err; found=false with no error is Absent | correct |
| `smoke_helpers_test.go` `copyHubTemplate` / ticker poll | the cleanup is registered after `CopyRegistered`'s own, so it runs first (LIFO); the ticker poll runs its first check at once | correct |
| `landlocally` new `ARefusedPushOfTheParent…` step | `finalize("four")` was already called at line 135, so the step adds no new state; the failure record is cleared even when an assertion fails | correct |

Findings: none.

Tool calls:
1. `prepush.go`: `guardedCommit` and `guardedPush`, the callers of `pullRequestRecordCommitter`, `wiring.go:245-275` (`sketchFinish`) and `arm.go` (`recipeHasEngine`). My context lacked them, and I needed them to check whether `committed` and `err` can co-occur, whether refusal can be nil, and whether eager evaluation has side effects.
2. `landlocally_integration_test.go`: `parentFixture.finalize` and the uses of `"four"`. My context lacked them, and I needed them to check whether the new step's `finalize("four")` adds state for the later step.

No throwaway repositories created.
