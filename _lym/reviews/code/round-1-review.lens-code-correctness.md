```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes with one concrete input.

**Cases run**

- `hubforge.Shape.name`
  - Case: `OneRepository` false with no pairs gives `.+`, so two-origin names don't change. With true it gives `.+@one-repository`, which no entry in `shapeRegistrations` matches, so `shapeRegistration` refuses it.
  - Correct.
- `buildTemplateIn`, one-repository branch
  - Case: the code-bare copy fails, then `mkdir` fails. Each ends in `tb.Fatalf`, which on `templateBuildTB` records the failure and exits the goroutine, so the slot is marked failed.
  - Success case: `cloneHub(..., origin, origin, ..., true)`, so `CodeBare` and `RecordsBare` both name the origin.
  - Correct.
- `buildTemplateIn`, two-origin branch
  - The commands match the base: the same `buildBareTemplate`, two copies, `mkdir`, then `cloneHub(false)`. Only the order of `mkdir` and the `buildBareTemplate` call moved, and neither starts git.
  - Correct.
- `requireBoardAtUpstreamTip`
  - Two-origin: upstream is `refs/heads/<b>` and the refspec is `HEAD`, the same `rev-parse` as before.
  - One-repository: `config --get branch.<b>.merge` goes through `gitkit.Git`, which trims its output (gitkit.go:70). With no merge key, git exits 1 and `Fatalf` names the command.
  - Head differs from tip: `Fatalf` names the upstream ref.
  - Correct.
- `copyTemplate` / `commitRelocatedBinding`
  - Every built template sets `boardPushRefspec`, so the refspec is never empty. A two-origin copy pushes `origin HEAD` as before; a one-repository copy pushes `HEAD:<merge ref>`.
  - Correct.
- `template_test` helpers `buildState`, `pushBoard`, `boardUpstreamRef`
  - On a two-origin board the merge ref is `refs/heads/<b>`, so the push is equivalent to the old `push origin HEAD`.
  - Correct.
- `assertOneOriginUnderTheCopy`
  - `buildBareTemplate` is the cached base, so `refs/heads/main` is compared with an independent code commit. The prefix check uses `copyRoot` plus the separator.
  - Correct.
- fabricengine `syncPairHub`, `takeoverRunHub`, `prefixedPairHub` builds
  - None calls `TempDir`, `Cleanup` or `Setenv`.
  - `takeoverRunHub` pushes only the pair's and the prime's records branches, never the board branch, so the tip check holds.
  - `prefixedPairHub` adds through the prefixed topology. The copy resets `Topology`, which `hubAt` otherwise sets to `NewTopology(Config{})` (template.go:570).
  - Correct.
- `newBroadTakeoverHub`, `newSyncPair`, `pairLocationAndBranch`
  - The branch is read with `CurrentBranch` right after the copy, before any checkout, so it equals the branch the old add returned.
  - Correct.
- `TestPushPairAnchored` reorder
  - Go 1.22 gives each iteration its own `i`, so `pairs[i]` belongs to its row. The copies belong to the parent `t`, whose cleanup runs after the parallel subtests.
  - The replayer is now registered after the copies, as the isolation rule asks.
  - Correct.
- `broadguards` `withPair` rows and `removedPair`
  - Rows with `withPair` false still copy the pairless hub. `removedPair` removes the template pair.
  - Correct.
- The checkouts table in `broadflows`
  - Row 1 used `NewTopology(Config{BranchPrefix: ""})` before. That equals the copy's default `NewTopology(Config{})`.
  - Correct.
- pairteardown `wireHandOverFixture`, `startLivePair`, `addLocalWork`, `pairWithLocalWork`
  - The planted record's branch, from `CurrentBranch`, equals the branch the old `added.Branch` gave.
  - The `TestRemoveOrphanPair` steps now run in parallel on their own copies. The pre-receive hook, the board entry and the `runproc` registration are all per hub, so they share no state.
  - Correct.
- `TestReadRunPulled`, `TestReadRun_ListingAndCache`, `TestPushRun_StopsShortOfAHeldRecordsCommit`, `primeAhead`
  - Each copy is taken before `InstallReplay`. `CloneSecond` is still taken per test.
  - Correct.
- `TestRemovalSeams`
  - The template pair is made before the prefix is seeded, as `pr-bare` was. The record steps use other slugs.
  - Correct.
- landingshed `setup`, `commitTrackedFilesAndAddPairs`, `plainTrackedHub`
  - A nil `tracked` takes the registration: the same commits, then the `task` and `parent` pairs, as before. A non-nil `tracked` builds per test.
  - The build commits on the prime and never on the board, so the tip check holds.
  - Correct.

**Findings:** none.

**Tool calls:**
1. Read `gitkit.Git` (gitkit.go:60-71) and grepped `cloneflow.go` for the merge ref. My context lacked whether `gitkit.Git` trims the `config --get` output that the one-repository refspec is built from. The cloneflow grep found nothing.

No throwaway repository was created.
