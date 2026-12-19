```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out as proposed (F1–F7).

**1. MEDIUM. F7: `**Blast radius:** fabric` in `_lym/landing/summary.md`, `## Merge danger`**

The proposal replaces a shared library with one of its consumers, so the line now names less than before. `contracts/specs/loom-final-summary-spec.md:84` defines it as "one word naming what breaks if the change is wrong". A wrong `HasUnpushed` or `Fetch` from `gitrepo` breaks code that does not go through fabric:
- board sync, `internal/boardengine/sync.go:69`
- the owner-set write, `internal/boardengine/ownerset.go:290`
- the pushers, `internal/runpusher/targetreads.go:78` and `internal/runpusher/parentseams.go:218`

The review's premise holds: `gitrepo` did not clearly cover the fabric store config write. The fix needs one word that covers both, such as `git`, or else to keep `gitrepo`.

**2. MEDIUM. F6: "No change here touches the stencil seed pass or the pusher" in the summary, `## What changes`**

The second half is false. The pusher calls `gitrepo` reads that this change rewrote: `HasUnpushed` (`targetreads.go:78`, `boardengine/sync.go:69`) and `Fetch` (`parentseams.go:218`). The conclusion "so the test could leave one running before this change too" rests on that sentence. The claim can only be that the change does not alter when a seed pass commits or starts a pusher, and that is read from the code, not observed.

**3. LOW. F1: the results table under `## To check by hand`**

The proposal puts a finished measurement in the section listing what a reader still has to check by hand. The table and its trailing sentence leave nothing to check, so they belong in `## What changes` or beside it.

The F1 "before" figures hold for `boardengine`: the `e44be096b` commit message gives 4,090 as that package's count at the branch point, so the drop to 3,259 is not that commit's doing. I did not check the other packages' before figures against their commits.

I found no case against F2, F3, F4 or F5.

Tool calls (no throwaway repository created):
- `git log` with dates and the `e44be096b` and `9e3094ab0` messages: my context lacked which tree the "before" figures came from.
- `grep` for the pusher's and board's `gitrepo` calls and the blast radius definition: my context held neither.
