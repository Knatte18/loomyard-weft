---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-scope
    location: internal/prreview/review.go#Review
    summary: The review pair's records branch is named after the author's branch (<head>-weft) and reaches origin, so the Wish's records bullet is not met and the claims that records stay local are false.
    fix: "Make the review pair's records collision-free and keep them off origin, then correct the claims. (a) Give `fabricengine.AddOptions` a way for an `OriginBranch` add to name its records branch from the slug instead of `fabriclayout.RecordsBranchName(opts.OriginBranch)` in `readBranches` (internal/fabricengine/add.go, the `weftBranch :=` line), so `lym pr review` gets a records branch such as `RecordsBranchName(cfg.BranchPrefix+slug)`. Also refuse, for an `OriginBranch` add, adopting a live `<head>-weft` from origin or deleting an archived leftover of it (the weft probe and the archived-leftover delete step in add.go). Unverified: whether fabric's other readers, such as `PairTaskBranch`, `ownedPairWeftBranch` and the teardown's records-branch read, derive the weft name from the code branch. If they do, the decoupled name must reach them too, and the fixer must read each before choosing this route. (b) Stop the review pair's teardown from pushing its records branch: the remove child's `ActionPush` (internal/fabricengine/remoteteardown.go `pushRecordsBranch`) runs for every `Remove`, including `lym fabric remove pr-<n>` and the dobby's `pairteardown.RemoveOrphanPair`. Either route the review pair's removal through `RemoveLocal`, or accept the push under a non-colliding name from (a) and drop the claim. (c) Make `internal/prcli/cli.go`'s review `Long`, `internal/prreview/doc.go` (\"the pair's records branch stays local\") and `_lym/landing/summary.md` say what the code then does. Add a row to `TestReview_MakesAPairOverTheHeadBranchAndOpensItsAgent` where origin's records store holds `<head>-weft` and assert it is neither adopted nor changed."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/prreview/head_test.go#fakeHeads
    summary: The prreview tests hand-write GitHub's answers above the code that reaches GitHub, which PATTERN-test-stand-ins forbids for an outside thing.
    fix: "Replace the hand-written GitHub stand-ins in internal/prreview/head_test.go (`fakeHeads`, the `github.PullRequest` literals of `TestHeadOf`) and internal/prreview/review_test.go (`scriptedHeads`). Put the stand-in below `githubHeads`: give `githubHeads` a constructor over a `*github.Client` the test binds to a replay transport, and answer each `GET /repos/{owner}/{repo}/pulls/{number}` from a recording of the real API that names its source. Run `headOf` over every such recording at tier0, per pattern/PATTERN-test-stand-ins.md's section on something outside the repository. `internal/testkit/ghrec` is the existing GitHub kit. Unverified: whether its Recorder and Replay serve a plain `PullRequests.Get` outside a `pullrequest` client, and whether this run can reach GitHub to record the open, closed, merged and fork answers. If no recording can be made here, raise that to the run's parent rather than keep hand-written answers. `OpenReviews` can keep taking a `HeadReader` built over the replay."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/prreview/review.go#Review
    summary: A local branch of the head branch's name surfaces fabric's ErrBranchExists remedy, which its own doc says is wrong for a caller on the prime, and Review always acts from the prime.
    fix: "In `Review`, after the `fabricengine.NewTopology(cfg).Add` call fails, check `errors.As(err, new(*fabricengine.ErrBranchExists))` and return an error of prreview's own. It names the branch, says the hub already has a local branch of that name, and gives the way forward from the prime: delete the stale local copy with `git branch -D <branch>` in the prime when nothing holds it checked out, or review the pull request in the worktree that holds it. Never offer `lym fabric checkout`. Update the refusal line in `internal/prcli/cli.go`'s review `Long` to match."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/battencli/leftoverpairs.go#DobbyOrphans
    summary: No test drives DobbyOrphans with a review-pair record, so wiring that tore down an open pull request's pair, or kept a closed one's, would pass every test.
    fix: "In the existing DobbyOrphans test (internal/battencli/leftoverpairs_integration_test.go), add a case with two review pairs standing on disk and recorded, one whose pull request reads open and one closed. Assert the open one is not listed and the closed one is. The record must be written through prreview's own writer, not by hand. Unverified: whether `DobbyOrphans` can take an injected `HeadReader` without a signature change. Today it builds `prreview.OriginHeads(prime)` inline, so the fix may need a seam in `DobbyOrphans` for the reader, filled from F2's recordings."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/prreview/review_test.go#TestReview_MakesAPairOverTheHeadBranchAndOpensItsAgent
    summary: No test pins that recordPair keeps the entry of another review pair that still stands, and a prune that dropped it would have the dobby tear down an open pull request's pair.
    fix: "In `TestReview_MakesAPairOverTheHeadBranchAndOpensItsAgent`, review a second open pull request from the same repository on a second pushed branch after #7. Assert the record then holds both `pr-7` and the second slug with their numbers. Replace the `len(rec.Pairs) != 1` check with that assertion."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-pair-remote.md:78
    summary: The rule document still defines an orphan pair as one no board entry or batten record names; the diff adds the review-pair keep and the closed-pull-request teardown.
    fix: "In pattern/PATTERN-pair-remote.md, change the orphan sentence: an orphan pair is one no board entry, batten record or open pull request's review-pair record names. Add that a review pair becomes an orphan once its pull request closes or merges, and that a failed GitHub read keeps it."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/prreview/agent.go#OpenAgentWithShuttle
    summary: The child lym shuttle open is waited on but its exit is not logged, which PATTERN-child-processes asks of every site that waits on a spawn.
    fix: "In `OpenAgentWithShuttle`, after `cmd.Output()` returns, log the child's end through `logger.Info`, naming the role, the directory and `runErr` (nil on a clean exit), before the envelope is parsed."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battencli/leftoverpairs.go#DobbyOrphans
    summary: A review-pair entry outlives its pair until the next lym pr review, so after the orphan teardown the dobby reads GitHub for that pull request on every probe tick indefinitely.
    fix: "In `DobbyOrphans`, before calling `prreview.OpenReviews`, drop from `reviews.Pairs` every slug that no listed non-main worktree resolves to (the `worktrees` list read just above). A removed pair's pull request is then never read."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/prreview/record.go#OpenReviews
    summary: The GitHub reads run one after another on the dobby's probe path, each bounded only by the 30 s headReadTimeout, so a hanging GitHub stalls the probe up to 30 s per recorded pair each tick.
    fix: "In `OpenReviews`, bound the whole pass with one `context.WithTimeout` of `headReadTimeout` over ctx, shared by every `reader.Head` call. Once that context is done, count each pull request still unread as open, as a failed read already is."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/doc.go:251
    summary: The package doc lists AddOptions as Parent, AdoptLocal, AdoptOnly and Beam, and names the refusals callers act on, without OriginBranch or ErrOriginBranchMissing.
    fix: "In internal/fabricengine/doc.go, add `OriginBranch` to the `AddOptions` sentence with one clause on what it does: a pair over a branch origin holds, adopted at origin's tip and never forked. Add `*ErrOriginBranchMissing` to the refusals sentence."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/doc.go:176
    summary: The dobby's package doc still defines an orphan pair as one that neither a board entry nor a batten record names.
    fix: "In internal/dobbyengine/doc.go, extend the orphan sentence: an orphan pair is one that neither a board entry, a batten record nor the review-pair record of an open pull request names."
  - id: F12
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The Blast radius line says fabric, but the diff also changes the dobby's orphan read, where an unreadable review-pair record fails every orphan reading hub-wide.
    fix: "In _lym/landing/summary.md, under Merge danger, set the Blast radius line to the one word `hub`."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/fabriccore/remoteleftover_test.go:183
    summary: The row NamedOriginBranchAbsent runs the same branch as the existing Absent row, since JudgeWarpLeftover returns on an empty tip before it reads live or fromOrigin.
    fix: "Delete the `NamedOriginBranchAbsent` row from the `warp` table in internal/fabriccore/remoteleftover_test.go."
  - id: F14
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/prreview/review.go#Review
    summary: Any stat failure on the pair path, such as a permission error, is reported as a pair that already stands.
    fix: "In `Review`, split the `os.Stat(path)` check: return the stat error wrapped with the path when it is neither nil nor not-exist, and keep the already-stands refusal for a nil error."
  - id: F15
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/prreview/review.go#Review
    summary: The pair stands before recordPair names it, so a dobby probe in that window posts an orphan notice for a live review pair.
    fix: "In `Review`, call `recordPair` before the `Add` call. When the add fails, drop the entry again through the same locked update, so a failed add leaves no record."
---

### [BLOCKING] The review pair's records branch is named after the author's branch and reaches origin

**Location:** `internal/prreview/review.go#Review`, through `internal/fabricengine/add.go` `readBranches`.

**Issue:** The Wish asks that the pair's records stay local, or sit under a name that cannot collide with the author's branches.
With `OriginBranch`, `readBranches` names the records branch `fabriclayout.RecordsBranchName(opts.OriginBranch)`, which is `<head>-weft`.
When the author's branch is itself a pair branch, that is the author's own records branch.
In that case the weft probe judges it live, and the add adopts it, or deletes an archived leftover of it on origin.
Every removal then pushes the pair's records branch to origin.
That covers both the `lym fabric remove pr-<n>` the verb names and the dobby's orphan teardown (`pairteardown.RemoveOrphanPair` → `td.Run` → `Remove`).
The remove child's `ActionPush` runs `pushRecordsBranch` whatever `--remote` says (`internal/fabricengine/remove.go:3`, `:70`; `remoteteardown.go:343`, `:370-381`).
The side effect the Wish lists, "a records branch named after someone else's branch", is still there.
The claims that records stay local, in the `review` Long, in `prreview/doc.go` and in the change description, hold only until the pair is removed.
The scope, correctness and affected-set lenses and the handler each found this independently.

### [BLOCKING] prreview's tests hand-write GitHub's answers

**Location:** `internal/prreview/head_test.go#fakeHeads`, with `scriptedHeads` in `review_test.go` and the literals of `TestHeadOf`.

**Issue:** `PATTERN-test-stand-ins` lets a test stand in for GitHub only below the one module that reaches it, answering recordings of the real thing that name their source, never hand-written content.
`fakeHeads` and `scriptedHeads` implement prreview's `HeadReader` above `githubHeads`, the code that calls GitHub, and their answers are written by hand.
`TestHeadOf` hand-builds `github.PullRequest` values.
The "function seam the module fills itself" exception does not cover a stand-in for an outside thing; the section on something outside governs here.

### [MEDIUM] The branch-exists refusal names a remedy wrong for the prime

**Location:** `internal/prreview/review.go#Review`

**Issue:** `ErrBranchExists`'s doc says its message's remedy, `lym fabric checkout` or `git branch -D`, is wrong for a caller on the prime, and that the type exists so a caller words its own.
`Review` always adds from the prime and passes the error through wrapped.
A pull request whose head branch the prime has checked out gets told to switch the prime.

### [MEDIUM] The dobby's review-pair keep has no test

**Location:** `internal/battencli/leftoverpairs.go#DobbyOrphans`

**Issue:** The keep for an open pull request's pair, and the teardown once it closes, guard against tearing down a live review.
No test reaches `DobbyOrphans` with a review-pair record, and `TestOpenReviews` covers only the helper.

### [MEDIUM] No test pins that recordPair keeps another standing pair's entry

**Location:** `internal/prreview/review_test.go#TestReview_MakesAPairOverTheHeadBranchAndOpensItsAgent`

**Issue:** The prune in `recordPair` decides which recorded pairs the dobby keeps.
The test records one pair only, so a prune that dropped every other entry would pass it.

### [MEDIUM] PATTERN-pair-remote still states the old orphan definition

**Location:** `pattern/PATTERN-pair-remote.md:78`

**Issue:** The rule says the prime's dobby tears down "an orphan pair, one no board entry or batten record names".
The diff adds a third keep, an open pull request's review pair, and a new route to teardown.

### [MEDIUM] The shuttle open child's exit is not logged

**Location:** `internal/prreview/agent.go#OpenAgentWithShuttle`

**Issue:** `PATTERN-child-processes` asks a spawn site to log the spawn, and to log the teardown wherever it waits for the child.
The function logs the spawn and waits through `cmd.Output()`, but logs nothing when the child ends.

### [LOW] Stale review-pair entries keep the dobby reading GitHub

**Location:** `internal/battencli/leftoverpairs.go#DobbyOrphans`

**Issue:** Only `recordPair` prunes the record.
After the orphan teardown removes a closed pull request's pair, its entry stays, and every probe tick reads that pull request again until the next `lym pr review`.

### [LOW] Sequential GitHub reads can stall the dobby's probe

**Location:** `internal/prreview/record.go#OpenReviews`

**Issue:** Each recorded pair gets its own read with a 30 s timeout under `context.Background()`, one after another, on the dobby's probe path.

### [LOW] fabricengine's package doc omits OriginBranch

**Location:** `internal/fabricengine/doc.go:251`

**Issue:** The doc enumerates `AddOptions` and the refusals callers act on, and leaves out the new option and `ErrOriginBranchMissing`.

### [LOW] dobbyengine's package doc states the old orphan definition

**Location:** `internal/dobbyengine/doc.go:176`

**Issue:** The doc still says an orphan pair is one that neither a board entry nor a batten record names.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md`

**Issue:** The diff changes the dobby's orphan read in `battencli`.
An unreadable review-pair record now makes `DobbyOrphans` fail, which stops every orphan reading in the hub, not only fabric's add.

### [LOW] A new leftover row duplicates an existing one

**Location:** `internal/fabriccore/remoteleftover_test.go:183`

**Issue:** `JudgeWarpLeftover` returns on `tip == ""` first, so `NamedOriginBranchAbsent` and `Absent` take the same path.

### [NIT] A stat failure reads as a standing pair

**Location:** `internal/prreview/review.go#Review`

**Issue:** `!os.IsNotExist(err)` also catches a permission error, which the refusal then reports as an existing pair to remove.

### [NIT] An orphan notice can fire between the add and the record write

**Location:** `internal/prreview/review.go#Review`

**Issue:** The pair stands before `recordPair` names it.
`dueOrphans` posts a notice on first sight, so a probe in that window reports the new review pair as an orphan.
