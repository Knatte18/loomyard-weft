```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to a goal point in the board entry.

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries. The board entry's `## Goal` has two goal points:
- **G1:** batten reports the git error it hit (corrupt object, bad revision) instead of naming origin.
- **G2:** batten points at the corrupt ref.

**Per change:**
- **C1, `ErrFetchFailedLocally` and `fetchFailure`** (`internal/fabricengine/codetipsettle.go:24-25`, `:60-79`). After a failed fetch it asks origin with `ls-remote`. When origin answers, it wraps the error as a local failure. Traces to G1.
- **C2, `FetchPairTips` and `FetchRecords` route their fetch errors through `fetchFailure`** (`codetipsettle.go:38`, `:55`), with their doc comments updated. Traces to G1; the doc comments are forced by that change.
- **C3, `unreadableTips`** (`codetipsettle.go:81-104`) scans `refs/heads` and `refs/remotes` with `cat-file commit` and reports git's error for each unreadable tip. Traces to G2, and to G1 through git's error text.
- **C4, `fetchRunForCatchUp` returns an `ErrFetchFailedLocally` error as is** (`internal/battencli/catchup.go:242`), and its doc comment is reworded (`:229-231`). Traces to G1.
- **C5, the new `TestHubCatchUp` case and the `emptyLooseObject` helper** (`catchup_integration_test.go:114-129`, `:216-228`). Forced, as the test of C1 to C4.
- No change traces to nothing, and no commit carries a `Pattern-Departure:` trailer.

**Per decision:**
- **G1:** built by C1, C2, C3 and C4, but only partly; see finding 1.
- **G2:** built by C3.

**Findings**

1. MEDIUM, scope. Location: `internal/battencli/catchup.go:183-184` (`pullBoltForCatchUp`). G1 is unbuilt for a corrupt object in the records store.
   - The catch-up runs `PullBolt` before `FetchRun`.
   - When the Bolt fetch fails, `Bolt.pullFetched` classes it as `BoltSkipFetchFailed` without asking origin (`internal/fabricengine/bolt.go:330-334`). Its detail says "re-run the command once the remote is reachable".
   - `pullBoltForCatchUp` then wraps that as `dobbyengine.ErrOriginUnreachable`.
   - The Bolt checkout shares the records store's config (`catchup_integration_test.go:52`), and I read it as sharing the object store too. Not verified in a throwaway repo.
   - If so, an empty loose object behind a records ref fails the Bolt fetch first. The pass then still says "origin is unreachable", and the new `FetchRecords` classification is never reached.
   - The reported case, corruption in the code store, is covered. G1 as worded ("reports the git error it hit … instead of naming origin") is not met on this catch-up step.
   - Fix: give the Bolt fetch failure the same "origin answers" probe, or route it through `fetchFailure`, before mapping it to `ErrOriginUnreachable`.

2. LOW, scope. Location: `internal/fabricengine/codetipsettle.go:74-75` (`fetchFailure`'s branch for when no tip is unreadable). G1 is only partly built there.
   - When origin answers but every tip reads (for example a corrupt tree, blob or ancestor commit), the error carries no git error naming the corrupt object.
   - It carries only gitrepo's "git exited N (run … for git's own diagnosis)" and an `fsck` pointer, because `gitrepo.Repo.Fetch` drops stderr (`internal/gitrepo/pull.go:51`, `:88`).
   - G1 asks that batten report the git error it hit. Here it points the operator at a command to run instead.
   - Fix: include git's own error for this case, for example the failing object that `fsck --connectivity-only` or the fetch's stderr names. Otherwise the parent should record that pointing at `fsck` is enough.

Tool calls:
- `grep` for `BoltSkipFetchFailed` and `ErrOwnerOriginUnreachable`: to check whether other catch-up steps still class a local failure as an unreachable origin. My context had only the call site in `pullBoltForCatchUp`.
- `sed` of `internal/fabricengine/bolt.go:315-340` and `grep` for `BoltDir`: to read how a failed Bolt fetch is classed and where the Bolt checkout lives. Neither was in my context.
