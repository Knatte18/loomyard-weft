# Fold heddlecli's hub tests into three flows over one hub shape

`internal/heddlecli` ranks among the costliest Go test packages by the processes and git calls its tests start.
Each of its subtests copied its own hub from one of three per-binary templates: a prime-anchored hub, one with a pair, and one anchored at `backend`.
Each template build clones a hub and packs its repositories, so the three builds made up most of the cost.
The tests now copy only the prime-anchored template, once per flow, and the package's cost drops by 44%. The change is test-only.

| `internal/heddlecli` | before | after |
| --- | --- | --- |
| processes | 283 | 159 |
| git calls | 283 | 159 |
| top-level tests | 1 | 1 |
| subtests | 19 | 3 |

The before figures are the package's recorded cost baseline.
The after figures come from one run on the branch.
Both ran on the same Linux machine with the same test selection.

## Design decisions

- `TestHeddleCLI` holds three ordered flows, each over one hub copy:
  - `RefusalsLockAndSyncOnAFreshHub` goes first with the checks that need an untouched hub: the hub-resolution refusals, refusals that save nothing, and the Bolt lock and commit check on the first write. Then come show, render under a held lock, the unmarked-file warning, the empty-targets refusal and the sync-failure paths.
  - `EntryOverrideAndImportVerbs` covers the entry verbs, a slug colliding with a shipped one, the override verbs, a malformed override file, a conditional entry and the PATTERN import.
  - `RendersAcrossWorktreesAndAnchors` covers the anchored render, the render into every live worktree, and render's choice of worktree, its exclude seeding and the prime write.
- Steps are plain function calls run by `runFlow`, not subtests.
  The first step that fails ends its flow, naming the step.
- When a step's assertion depends on state an earlier step left, the step resets that state first.
  It reseeds the store, removes the prime's rendered agent files, or switches the override setting off and removes its file.
  The step that holds the Bolt lock releases it before the next step.
  The step that moves the Bolt checkout moves it back.
- The `backend` anchor now comes from a pair: the third flow adds one with `hubforge.AddPair` and moves it there with `hubforge.ReanchorPair`.
  That replaces the pair-carrying and `backend`-anchored templates.
  The anchored render runs from the pair's anchor, and the every-worktree step reads the pair's files at that anchor.
- That pair seeds `backend`-prefixed exclude lines that `stripExcludeLines` keeps.
  So the refused-render step now checks that the exclude file is unchanged, where it used to check that no excluded name appears anywhere in the file.
  A refused render that seeded the prime's lines still fails it.
- Every rule the 19 subtests checked is still checked by a step of a flow.

## Merge danger

**Door:** two-way
**Blast radius:** tests
