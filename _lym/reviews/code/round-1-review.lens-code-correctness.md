```yaml
lens: code-correctness
outcome: reported
```

**Each function / branch — case run — result**

- `runsHubRegistration` (runshub_helper_test.go:38):
  - First call with `["one"], true` → builds key `loomcli-runs-one-worked-true` and stores it under the mutex; a second call with the same args returns the same pointer, so hubforge's `slotFor` address check passes. Correct.
  - Same slugs with `worked=false` → distinct key, so a distinct template. Correct.
  - Empty slugs → unreachable, since `newQueueHub` routes zero slugs to `newParentFixture` (finalize_queue_integration_test.go:72).
  - The Build closure captures a copy of the slugs and the immutable `worked` flag, so copies share no mutable state.
  - Failed build → `templateFor` sets `slot.failed`, and every later CopyRegistered of the key Fatalfs (template.go:166-174). Correct.
- `newRunsFixture` (runshub_helper_test.go:66):
  - Board entries match `addRun`'s for a non-beam, no-parent run; the board is pushed once.
  - `branches[slug]` is read from the pair's current branch, which equals the add branch (the work commit does not move it).
  - `InstallReplay` runs before the copy, as in `newParentFixture`. Correct.
- `newQueueHub` branches → zero slugs gives a bare fixture; ≥1 slug gives a worked runs fixture, equal to the old addRun+work per slug. Correct.
- `TestFinalizeQueue_LandsOneRunAlone` added assertions:
  - `head` is now read after `q.deps`, but deps→finalize→atFinalize writes only status and description files and commits nothing on the code branch.
  - KeptTip is the task head at keep time (landingrecord.go:43,62). Correct.
- Three-run batch (`ThreeRunsLand…AndEachRecordsItsOwn`):
  - `HEAD~2`/`HEAD~1` taken after the leader's call name one's and two's chain commits (three at HEAD).
  - They are read before the member's call, so its records commit cannot shift them.
  - `from == first` holds, since the member's size base is the leader's commit. Correct.
- Merged clash/echo batch:
  - Join order clash, echo, three. BuildChain marks clash conflicted (outcome conflict) and echo held (left out, no outcome) (finalize_batch.go:139-150).
  - Three lands. Pair-add order follows map iteration but is immaterial. Correct.
- Merged leave-out batch — each cause traced in finalize_batch.go; no cause masks another:
  - homeless → skipped at take, since its seams cannot be built (:85-88); no outcome, not landed.
  - Pre-take causes (ended, elsewhere, foreign, fixed, ruled, behind, blocked, requested) → each judged by `judgeMember` in `landPrefix` after the first gate. `landPrefix` judges every prefix member, not just the first, so each is marked by its own check in one pass (:464-475).
  - Post-take causes (unjudged, paused, moved, orphan) → they pass `stands()` at take (:89): owner alive, no pause, head and config unchanged.
  - The onRestore act fires inside gateChainCommit's deferred restore, before landPrefix. So unjudged fails its judging read (logged, left out), and paused, moved and orphan fail `stands()` in that same landPrefix. That is the after-take path, not a take-time filter.
  - foreign's owner flip is set and restored inside its own ParentOwner read, after the leader's `ownerChecks` (:453). A pull of elsewhere's origin-only takeover would not change elsewhere's verdict, because OwnedElsewhere pulls first anyway (deps.go:170).
  - The rebuild with one and three lands both; batch max 20 covers 15 entries.
  - The orphan sleep process is killed by `stop` in the act and again by t.Cleanup if the act never fires. Correct.
- `TestBeamHub_DecisionSeamsAndTheProjectRecordCommit`, in order:
  - The read-only seams run first, then the project record commit in the beam worktree.
  - The shortname removal touches only the board dir, which the commit does not restore. The refusal's substring check would fail on any other error, so an earlier step cannot mask it. Correct.
- Fixture swaps in landlocally/parentpush:
  - The `worked` flag matches each old sequence: `work` called right after addRun maps to true; `work` called later or never maps to false, with the explicit `work` kept.
  - The add order of `moved` and `one` changed in `ARefusalOverARunOwnedElsewhere…`, which is immaterial to what is asserted. Correct.

**Findings:** none.

Tool calls:
1. Grep for KeptTip writers and the batch take/leave-out sites in internal/landingshed — the take, stand and keep logic was not in context.
2. Read finalize_batch.go 30-160 and 449-500 and landingrecord.go 40-70 — to trace `stands`, `takeBatch`, `leadBatch`, landPrefix's judge loop and the kept-tip write.

No throwaway repositories created.
