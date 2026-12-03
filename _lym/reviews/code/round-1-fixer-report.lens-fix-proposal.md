```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal check of F1 and F3, both fixed as the review proposed.

**LOW**: `internal/loomcli/pawlwiring.go#dropForkedAccounts` (F1). The commit now runs when nothing is forked, so its fixed subject can describe a drop that never happened.
- **Case:** the parent sets neither account key, and the unmarked pair's `beam.yaml` has an uncommitted edit, such as a hand-edited `max_runs`. The first mark commits that edit as "loom: drop the accounts the beam <slug> forked with from its beam.yaml". Before the fix, `len(forked) == 0` returned without committing.
- **Reach:** it is narrow. It needs a hand edit or a config write whose own commit failed; I did not confirm that `lym config --set` commits through its `sync` seam. No data is lost, and the retry case the finding targets gets an accurate subject.

No finding on F3. The skip keys on `PullRequest.BeamRecord != nil`, which `landingDeps` sets for the pawl recipe. `memberLandingDeps` passes each member's own seed recipe to `landingDeps`, so a batch member's notice follows its own kind. A task forked while the beam still held the copied keys has tip equal to fork point, and the notice's stated rule names no such key.

I created no throwaway repositories.

Tool calls:
1. `sed` of `landingdeps.go` `memberLandingDeps` and `finalize_batch.go`, plus a grep for `MemberDeps` and `BeamRecord`: my context lacked how batch members get their deps.
2. `grep` and `ls` over `internal/configcli` for commit calls: my context did not show whether config writes commit.
3. A second `grep` over `configcli.go`, `menu.go` and `doc.go`: the first named a file that does not exist and matched nothing.
