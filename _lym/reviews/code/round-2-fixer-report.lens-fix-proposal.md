```yaml
lens: fix-proposal
outcome: reported
```

Findings (lens fix-proposal, challenging F1's local-removal proposal):

1. **MEDIUM** — `internal/prreview/doc.go`, `internal/prcli/cli.go` Long (review verb), `internal/pairteardown/doc.go` "Leftover pairs" text. The text says the local removal keeps the records branch off origin under the author's name. The removal is not the only route that pushes `<head>-weft`.
   - `fabric push`, the weft verbs, and the detached pair push (`SpawnPairPush`, `SpawnStatusPush`) push the records branch from a standing pair. Their callers include `fabriccli/spawn.go:14,19`, `fabricengine/reconcile.go:299` and `loomcli/pawlwiring.go:103`.
   - The review agent runs inside the pair, so one of its records commits or `lym fabric push` calls can push `<head>-weft` while the pair stands.
   - The review flagged this as unverified. The fix neither read nor guarded it. The text now reads as if the Wish's records bullet is met, while the push gap stays open.
   - The new test only observes the removal path. I checked no caller of those spawn functions for a review-pair gate, so the gap is unconfirmed but unguarded.

2. **LOW** — `internal/pairteardown/leftover.go` `removeReviewPair`, `Snapshot: true` with `Force: false`.
   - `RemovePair` takes the snapshot before `t.remove` refuses a dirty pair. A `lym pr remove` that the dirtiness check refuses still leaves a local snapshot tag (`takeSnapshot` runs ahead of `t.remove`).
   - Each retry without `--force` adds another tag.

3. **LOW** — `lym fabric remove pr-<n>` is still ordinary and still pushes the records branch, and `internal/fabriccli/remove.go` does not refuse a recorded review pair. Only prose steers the operator away from it. `pairteardown.Request.rerunCommand` and the lock refusals still name `lym fabric remove <slug>`, which is wrong advice for a review pair (`teardown.go:48-52`).

4. **LOW** — Neither new test checks that the local removal leaves the pair's local `<head>-weft` branch absent or present. If the removal keeps it, a later `lym pr review` of the same pull request meets a records-branch collision, which `addFailure` words only for the code branch. I did not read `removeRun` to confirm either outcome.

No throwaway repositories created.

Tool calls (1 of 6):
1. Bash grep for `SpawnPairPush`/`SpawnStatusPush` callers and the `WeftBranch`/`weftBranchExists` sites in `fabricengine/remove*.go`: my context did not show who pushes records outside a removal, or how the local removal treats the weft branch.
