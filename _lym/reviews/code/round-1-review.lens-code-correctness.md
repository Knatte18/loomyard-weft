```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes on one concrete input and checked the result.

**Per function or branch: the case run, and whether it is correct**

- `fabriccore.GatherRealignFacts` (`internal/fabriccore/boltrealign.go:216-260`):
  - `values` nil or empty: `LastHeld` stays empty, so the verdict keeps the ordinary path. Correct.
  - `values` holds `""` and duplicate SHAs: both are skipped, and each SHA is asked once. Correct.
  - `IsAncestor` returns an error on the first value: the zero facts and the error come back. Correct.
  - Origin's tip descends from `LastHeld`: it returns before any chain read. Correct.
  - `Chain(LastHeld)` fails, then `Chain(originTip)` fails: the error is returned. Correct.
  - Head equals `LastHeld`: `CommitsNotIn` returns `[]string{}`, so `Local` is empty. Correct.
  - Head descends from no value: every distinct value is probed with its own git process. The answer is correct, but the cost has no bound (F1).
- `twins`: two commits with the same tree, message, author and second-precision dates but different SHAs and parents read as twins. Committer identity is not compared, which D6 does not ask for. Correct.
- `RealignVerdict`, all seven acceptance rows, traced through the fake history: each gives the expected kind. Correct.
  - Extra case: head past `LastHeld`, no twin, day folded. It keeps the ordinary path, so no local commit is dropped. Correct.
- `RealignBase`: Keep gives `""`, Move and Replay give `LastHeld`. Correct.
- `EffectiveDays`:
  - Nil chain gives an empty slice.
  - The first commit's `previous` is `""`, and `max` keeps its own day.
  - A future date is capped at today.
  - A negative offset converts to UTC; the `-02:00` row gives `2026-12-03`.
  - The `yyyy-mm-dd` string comparison orders days correctly.
  - Correct.
- `SquashTrailer`:
  - No trailer gives `("", false)`.
  - `baseline` reads as the baseline.
  - `2026-13-01` fails the parse.
  - Two trailer lines: the last one wins, because `TrailerValue` reads the last value.
  - `TrailerValue` (`internal/fabriccore/trailer.go:126`) matches the key on any line of the message, not only the trailer block. A body line naming the key would therefore count. That is a pre-existing contract and not a defect for squash commits lym writes.
  - Correct.
- `ChainFoldsDay`:
  - A baseline whose effective day is on or after `day` folds it.
  - A dated trailer folds only its own day.
  - Empty chain gives false.
  - `days[i]` lines up with `chain`, because both come from the same slice.
  - Correct.
- `BoltPullRule`:
  - Behind only: fast-forwards, and realign is never read.
  - Ahead and behind with `RealignRead` false: asks `bolt_realign` under the lock.
  - `RealignErr` set: the rule ends, and `BoltPullVerdict` returns the error.
  - Move or Replay verdict: the action carries `Base`.
  - Correct.
- `BoltLocalCommits`: with a realign it returns `Realign.Local`, otherwise `Ahead`. Correct.
- `ReplayRule` with `Base` set and empty `Ahead`:
  - The flow continues to an empty commit read, then a pick of zero commits. `cherryPickOnto` runs `ResetKeep(onto)` with nothing to pick (`destroy.go:2560`), so the board moves onto origin's tip.
  - A dirty path in the way gives `ErrReplayDirty`.
  - Correct.
- `replayRead.readAhead` with a base:
  - `Ahead = CommitsNotIn(start, base)` reversed, oldest first.
  - `MergeBase = base` feeds the by-entry applies.
  - `headCommit` fails, or `CommitsNotIn` fails: the error is returned.
  - Correct.
- `runReplay`, `replayBolt`, `replayWeft` and `realignBolt`: the base is threaded through, and `""` keeps the old behaviour. Correct.
- `replayBoardCheckout` with `action.Base` set calls `realignBolt`; empty calls `replayBolt`. Correct.
- `judgeBoltRealign`:
  - `HeadRef` fails: the error is wrapped.
  - Detached HEAD: zero facts, so the ordinary path. Correct.
- `readBoltRealign` on a tracking ref with no reflog: git 2.5x prints nothing and exits 0. I checked this in a throwaway repository. The values come back empty, the verdict keeps the ordinary path, and nothing fails. The code is correct, but it contradicts the change description's claim that such a Bolt fails the realign read (note N1).
- `replayOrRealignBolt`:
  - The judge fails: the error is returned, and `reconcileRecordsBranch` returns it through its default case.
  - Base empty: replays. Base set: realigns and returns the base.
  - Correct.
- `realignOrReplayBoltOntoUpstream`:
  - `UpstreamSHA` returns `ErrNoUpstream`: the error is returned, as before.
  - Realign hits `ErrReplayDirty`: reported as a deferral.
  - Realign hits a conflict: the error is returned.
  - `endedByOrigin` is handed `facts.Local`.
  - Correct.
- `reconcileRecordsBranch`, Bolt case:
  - A conflict in a realign lists `CommitsNotIn(head, T)`.
  - A move ends level with origin's head.
  - A Bolt another process already realigned reads level before the mover runs.
  - Correct.
- `judgeBranch`: a diverged Bolt branch reads the realign facts; one that is ahead or not a Bolt skips them. Correct.
- `JudgeBranch`, new Bolt case: it gives `needs_replay`. That is the same state the existing `Repo != RepoCode` fallthrough gives the same facts, so the result is correct but the branch changes no output. The handler covers it.
- `readOriginEnded`:
  - A realigned Bolt uses `judged[i].Realign.Local`; `judged` lines up index for index with `outcomes`.
  - Those commits come from the judge time, not from the head read now (F2).
- `gitrepo.Repo.FirstParentChain`:
  - Invalid tip gives `ErrInvalidSHA`.
  - The `-z` records split on NUL. `SplitN(…, 7)` keeps a `\x1f` inside the message.
  - A record with fewer fields returns an error.
  - The integer date parses fail with an error.
  - `--no-show-signature` stops signature lines.
  - `%an` and `%ae` are not mailmapped.
  - Correct.

**Findings**

- **F1 — MEDIUM — design.**
  - Location: `internal/fabriccore/boltrealign.go:218-232` (`GatherRealignFacts`), with `internal/fabricengine/boltrealign.go:23-30`.
  - Summary: when the head descends from none of the reflog values, the loop starts one `git merge-base --is-ancestor` process for every distinct value, with no bound. This runs under the board write lock and the push lock, on every pull and every reconcile.
  - When it happens: D6 names this case. A Bolt whose last-held entry git has expired after the squash reaches it keeps the diverged path. Each later fetch adds a value the head does not descend from, and the record's measured reflog held 20,036 entries. Every pull then repeats thousands of ancestry processes over a history of about 45k commits while it holds the board write lock.
  - Evidence: the loop at `internal/fabriccore/boltrealign.go:219-232`; `Reflog` returns every entry (`internal/gitrepo/refscan.go:200-216`).
  - Fix: answer membership in one read. For example, list the head's ancestors once, or use one `rev-list` over the values, and intersect with the values newest first.
- **F2 — LOW — design.**
  - Location: `internal/fabricengine/originreconcilemoves.go:575-583` (`readOriginEnded`).
  - Summary: for a realigned Bolt, the ended-set candidates come from `judged[i].Realign.Local`. That list was read at judge time, under the remote-refs lock only, while `head` is read again here with `CurrentSHA`.
  - Effect: a board commit written between the two reads is missing from the candidates. Its ended run is then replayed instead of set aside. The old code computed `ahead` from the head it had just read.
  - Fix: compute `CommitsNotIn(head, RealignBase(judged[i].Realign))` here.
- **F3 — LOW — design.**
  - Location: `internal/fabriccore/boltrealign.go:244-255`.
  - Summary: when the verdict keeps a Bolt diverged (a rollback, or an absent Bolt past the window), every later pull and reconcile reads two whole first-parent chains, every message included. The record's measured board chain held about 45k commits. The pull repeats this under the board write lock until the operator resolves the divergence.
  - Evidence: `internal/fabricengine/boltrealign.go:72-74`; `FirstParentChain` at `internal/gitrepo/firstparentreads.go:49-90`.

**Note N1 (outside this lens, for the handler):** `_lym/landing/summary.md:63` says a Bolt whose tracking ref keeps no reflog fails the realign read. My git check showed that `git reflog show <ref>` on such a ref prints nothing and exits 0. The values are then empty, and the Bolt silently keeps the ordinary path.

**Tool calls**

1. Grepped `PushRebaseFree` and `TrailerValue`: I needed whether a Bolt push updates the tracking ref, and how the trailer is read. My context held neither.
2. Ran a throwaway git check of `reflog show` on a ref with no reflog: my context did not hold git's behaviour there. I created `.scratch/gitcheck-code-correctness` and removed it with `rm -r` in the same command.
