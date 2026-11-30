---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The Bolt fetch is classed in fetchForPull, not in pullFetched as proposed: pullFetched runs under the push and board write locks, so the ls-remote probe there would make board writes wait on the network, which Bolt.Pull's doc comment rules out."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed emptied tree object does not reach the fallback: the row passed the catch-up's fetch and failed later at the push. The row holds a lock file on a tracking ref the fetch must write, which fails the fetch with every tip readable."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

- F1 (`d730b5718`): `fetchFailure` returns a transport failure as it is, before the `ls-remote` probe, and the doc comments say so.
- F2 (`d21944629`): `fetchForPull` classes a failed Bolt fetch through `fetchFailure`.
  `pullFetched` skips a local one as the new `BoltSkipFetchFailedLocally`, with the error text as its detail.
  - Readers of the skip values: the `boardengine` switches and `pullBoltForCatchUp` send the new value to their default branch, which carries the detail.
  - The unverified fact that the Bolt checkout shares the records store's object store is not needed by the code: `fetchFailure` runs in the Bolt's own checkout.
- F3 (`51a03edff`): rows for an emptied records branch tip, and the `ErrFetchFailedLocally` assertion on the existing empty-object row.
  The unverified fact holds: the records sibling's fetch fails on an empty tip object.
- F4 (`51a03edff`): rows for an emptied tracking-ref tip and for the `fsck` fallback.
- F5: the proposed sentence is in the change description.
  The description also covers the F1, F2 and self-check changes, and its Blast radius is now `fabric`.
  `lym loom validate-description` passes.
- F6 (`d040df42b`, `b2b143803`): the `CatchUpWaitFailed` comment names the local run fetch.
  The comment-line gate found the first wording wrapped mid-sentence and over the line limit.
  `b2b143803` rewrites it as two sentences, one per line.
- Self-check (`b968e60c7`, `113435c3b`): `Repo.Fetch` wraps the new `gitrepo.ErrFetchTransport` when git's stderr names a failure in transit, and `fetchFailure` returns such a failure as it is.
  The unread-refs error now names `git fsck`, and the file header, two comments and the Blast radius line are corrected.

### Behaviour the parent should know

A Bolt fetch that fails locally while origin answers no longer reads as an unreachable origin.
Callers that fell back to the local board on an unreachable origin, such as `ReadRunPulled` and `lym batten cancel`, now refuse and name the error.

A transit failure whose stderr matches none of `gitexec`'s transport phrases is still classed as local.

### Red checks

Each broke the code, saw the tier 1 run fail, and restored it.

- `TestHubCatchUp`, records-side wrap removed from `FetchRecords`: the records-branch and tracking-ref rows failed, reading "origin is unreachable".
- `TestHubCatchUp`, `fsck` fallback text altered: the every-tip-readable row failed on the missing text.
- `TestHubCatchUp`, code-side wrap removed from `FetchPairTips`: the existing empty-object row, with its new sentinel assertion, and the every-tip-readable row failed.
- `TestHubCatchUp`, `refs/remotes` dropped from `unreadableTips`: the tracking-ref row failed on the missing ref.
- `TestRemoteFailurePaths`, `ErrFetchTransport` wrap removed: the unreachable-remote row failed.
  The added refused-path row asserts the absence of the sentinel and passes with the wrap removed.

No test pins the `BoltSkipFetchFailedLocally` skip, or that `fetchFailure` returns a transport failure without probing.
The review raised no coverage gap for either, so none was added.

### Test runs

Tier 0 and tier 1 ran over the changed packages and the packages that call the Bolt pull.
Tier 1 passed.
Tier 0 has one failure, `TestBareTemp_NoCreationInTheBareSystemTempDirectory`, on `docs/research/platform/landlock-resolve-unix-probe/main.go:90`.
This branch does not touch that file.
After the two self-check commits, tier 1 ran again over `internal/gitrepo` and `internal/battencli` and passed.
The later comment-only repair in `internal/dobbyengine` was checked with `lym loom fmt` and `go vet`, with no test run.

## Self-check

- fix-code-correctness, MEDIUM, only a timeout or stall counted as a transport failure: fixed.
- fix-code-correctness, LOW, the unread-refs skip detail named no way forward: fixed.
- fix-consistency, MEDIUM, Blast radius understated the reach: fixed.
- fix-consistency, LOW, the `t.Setenv` comment did not fit every row: fixed.
- fix-consistency, LOW, the `codetipsettle.go` header omitted the classing of failed fetches: fixed.
- fix-proposal, BLOCKING, a quick transport failure on the Bolt fetch skipped as local: fixed.
- fix-proposal, MEDIUM, texts claimed every transport failure was excluded: fixed.
- fix-affected-set, MEDIUM, Blast radius understated the reach: fixed.
- fix-affected-set, MEDIUM, the "other than on its transport" wording overclaimed: fixed.
- fix-affected-set, LOW, the unread-refs skip detail named no way forward: fixed.

## Disputed

## Deferred

## Rulings
