```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes against a concrete input, including empty values and failed calls.

**Per function or branch: the case run, and whether it is correct**

- `fabriccore.addStop`, the `FromOrigin` row:
  - `FromOrigin` with an empty `CodeAdoptTip` stops with `OriginBranchMissing`. Correct.
  - When the local branch exists, the earlier `AddRefusalBranchExists` row fires first. Correct.
- `fabriccore.JudgeWarpLeftover`:
  - An empty tip returns `("", false, false)`, and `addStop` then refuses. Correct.
  - A tip with `fromOrigin` returns `(tip, true, false)`, whatever the ancestry. Correct.
- `fabricengine.judgeWarpLeftover` with `fromOrigin`: the ancestry read is skipped. Correct.
- `fabricengine` `readBranches` and `readProbes`:
  - With an `OriginBranch` absent locally, the code probe runs, `addActions` lists the fetch, and `addWorktree` runs `--track -b`. Correct.
  - Under `SkipGit` or `SkipPush`, `probeCode` is false and `CodeAdoptTip` stays empty, so the add is refused as missing. This matches the doc. Correct.
  - When origin holds `<head>-weft`, the weft probe judges the author's records branch live, and the add adopts it. **Defect, finding 1.**
- `ErrOriginBranchMissing` mapping in `verdictError`: correct.
- `prreview.headOf`:
  - A nil head repo gives `FromFork=true` and an empty `Repository`. Correct.
  - Merged and closed map as the table expects. Correct.
- `githubHeads.Head`: a failed read is wrapped with the number and the repository. Correct.
- `OriginHeads`:
  - A non-GitHub URL is refused, naming the URL. Correct.
  - A missing token is refused. Correct.
- `Review`, with the GitHub read failing: the error is returned before anything is made. Correct.
- `Review`, closed, merged and fork branches:
  - A closed or merged pull request is refused with no pair. Correct.
  - A fork is refused with no pair. Correct.
  - A gone fork's message reads "the fork a repository GitHub no longer has": awkward, but correct.
- `Review`, `os.Stat` on the pair path:
  - A missing path proceeds. Correct.
  - An `EACCES` stat error is reported as "already stands". **Misreported, finding 4.**
- `Review`, the add refused because a local branch of the head name exists: the error wraps `*ErrBranchExists`, whose remedy is wrong for a caller on the prime. **Finding 2.**
- `Review`, `recordPair` failing after the add: the pair stands, and the error names the removal. That is a consistent, documented state. Correct.
- `Review`, `ResolveWorktree` or `OpenAgent` failing: `AgentError` is set and the result is returned. Correct.
- `recordPair`:
  - With a nil map, the map is initialised. Correct.
  - A recorded slug whose worktree is gone is dropped. Correct.
  - A stat error other than not-exist keeps the entry. Correct.
- `OpenReviews`:
  - Zero pairs opens no reader. Correct.
  - A failed open keeps every pair. Correct.
  - A failed read on one pair keeps it. Correct.
  - A closed pull request whose pair the orphan teardown already removed: the entry is never dropped, because only `recordPair` prunes. The dobby then reads GitHub for it on every probe tick, indefinitely. **Finding 3.**
- `DobbyOrphans`: the GitHub reads are sequential, each with a 30 s timeout, inside the dobby's probe. With GitHub hanging and N pairs, the probe blocks for N × 30 s. **Finding 5.**
- `OpenAgentWithShuttle`:
  - Empty output makes `lines` equal `[""]`, so the unmarshal fails and the error carries `runErr`. Correct.
  - `ok:false` returns the child's error. Correct.
  - A non-zero exit with a valid `ok:true` envelope is impossible in practice.
- `prcli` `reviewCmd`:
  - `"0"`, `"-3"` and `"abc"` are refused. Correct.
  - `OriginHeads` is refused before `Review`. Correct.
- Ordering between `Add` and `recordPair`: a dobby probe tick between the two sees `pr-<n>` as an orphan and posts a notice once. **Finding 6.**

**Findings**

1. **BLOCKING, design.** `internal/fabricengine/add.go:417` (`weftBranch := fabriclayout.RecordsBranchName(codeBranch)`), reached from `internal/prreview/review.go:546`.
   The review pair's records branch is `<head>-weft`, the same name as the author's own records branch when the head branch is a lym pair branch.
   - When origin holds that branch with no archive tag covering it, `JudgeWeftLeftover` (`internal/fabriccore/remoteleftover.go:89`) judges it live. The add then adopts and fast-forwards the author's records into the review pair.
   - When an archived leftover covers it, the add deletes it on origin (`internal/fabricengine/add.go:921-930`, "replace archived leftover weft branch on origin").
   - The pair's later removal, whether by `lym fabric remove` or the dobby's orphan teardown, pushes the weft tip to origin (`internal/fabricengine/remove.go:3`, `:70`). That moves a branch named after the author's.

   This breaks the Wish bullet "Keeps the pair's records local, or under a name that cannot collide with the author's branches". It also contradicts "the pair's records stay local" in `internal/prcli/cli.go` and `internal/prreview/doc.go:68`.
   Evidence: `remoteleftover.go:65-90`, `add.go:921-930`, `remove.go:70`.

2. **MEDIUM, design.** `internal/prreview/review.go:546-548`.
   A local branch of the head's name is refused with `*ErrBranchExists`, wrapped. Its message offers `lym fabric checkout <branch>` and `git branch -D <branch>`.
   `ErrBranchExists`'s own doc (`internal/fabricengine/add.go:114`) says this remedy is wrong for a caller on the prime, and `Review` always runs from the prime.
   Two cases make that remedy harmful:
   - A head branch the prime itself has checked out, such as a same-repository pull request from `main` into a release branch, gets told to switch the prime or delete its branch.
   - The type exists "so a caller can … word its own remedy", and `Review` words none.

   Evidence: `add.go:112-128`, `review.go:546-548`.

3. **LOW, design.** `internal/prreview/record.go:388-401` and `:411-435`.
   An entry is pruned only when a later `lym pr review` writes the record. After the orphan teardown removes a closed pull request's pair, the dobby's `OpenReviews` keeps reading GitHub for that number on every probe tick, indefinitely, for a pair that no longer exists. With no token, it keeps logging the failure episode for it.
   `OpenReviews` and `DobbyOrphans` never prune and never skip a slug that no worktree stands for.
   Evidence: `record.go:388-435`, `leftoverpairs.go:45-51`.

4. **NIT, design.** `internal/prreview/review.go:523`.
   `!os.IsNotExist(err)` treats any stat failure, such as a permission error, as "a pair already stands". It then misreports the cause and names a removal of a pair that may not exist.
   Evidence: `review.go:523-526`.

5. **LOW, design.** `internal/battencli/leftoverpairs.go:49-51` and `internal/prreview/record.go:416-433`.
   The GitHub reads run one after another on the dobby's probe path, under `context.Background()`, each bounded only by the 30 s `headReadTimeout` (`head.go:124`). A slow or hanging GitHub stalls the dobby's probe for up to 30 s per recorded pair on each tick.
   Evidence: `leftoverpairs.go:49`, `head.go:183`.

6. **NIT, design.** `internal/prreview/review.go:546-555`.
   The pair stands before `recordPair` names it. A dobby probe in that window lists `pr-<n>` as an orphan and posts the orch an orphan notice for a live review pair, because `dueOrphans` posts on first sight (`internal/dobbyengine/orphan.go:77-86`).
   Recording before the add, then dropping the entry on a failed add, would close the window.
   Evidence: `review.go:546-551`, `orphan.go:77-86`.

**Tool calls**

1. Read the `dropTracking` and `fetchCodeBranch` bodies, the weft probe sites, and `JudgeWeftLeftover`. The manifest lacked the weft liveness judgement that decides whether the add adopts origin's `<head>-weft`.
2. Read the `ErrBranchExists` message and doc, and the archived-leftover weft delete step at `add.go:915-935`. The manifest lacked both.

I created no throwaway repositories.
