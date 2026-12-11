# Card 2 — squash-fold-rule

**Create:**
- `plan:internal/fabriccore#BoltSquashGroup` -> `type BoltSquashGroup struct`
- `plan:internal/fabriccore#BoltSquashPlan` -> `type BoltSquashPlan struct`
- `plan:internal/fabriccore#PlanBoltSquash` -> `func PlanBoltSquash(chain []ChainCommit, now time.Time) BoltSquashPlan`
- `plan:internal/fabriccore#boltSquashMessage` -> `func boltSquashMessage(group BoltSquashGroup) string`
- `plan:internal/fabriccore#SquashedChain` -> `func SquashedChain(chain []ChainCommit, plan BoltSquashPlan) []ChainCommit`
- `plan:internal/fabriccore#CheckSquashedChain` -> `func CheckSquashedChain(read, rebuilt []ChainCommit, plan BoltSquashPlan, now time.Time) error`
- `plan:internal/fabriccore_test#TestPlanBoltSquash` -> `func TestPlanBoltSquash(t *testing.T)`
- `plan:internal/fabriccore_test#TestCheckSquashedChain` -> `func TestCheckSquashedChain(t *testing.T)`

**Extends:**
- `internal/fabriccore/doc.go`

**Uses:**
- `internal/fabriccore#ChainCommit`
- `internal/fabriccore#EffectiveDays`
- `internal/fabriccore#SquashTrailer`
- `internal/fabriccore#SquashBaseline`
- `internal/fabriccore_test#committedAt`

**After:**
- `1-chain-committer-identity`

**Intent:** Add D2's fold rule and D3's check to `internal/fabriccore/boltsquashday.go`, pure, with no git or I/O (PATTERN-fabric-core).

`PlanBoltSquash` reads the board branch's first-parent chain, root first, and the time now:
- The cutoff is 00:00 UTC of the day seven days before now's UTC day.
- Each commit's day is its `EffectiveDays` value, so a commit dated before its predecessor takes the predecessor's day and a future-dated commit counts as today's.
- The folded prefix is the leading run of commits whose `SquashTrailer` reads; `BoltSquashPlan.Kept` counts it.
  Those commits stay as they are, so the folded prefix keeps its commit ids from one squash to the next.
- With `Kept` zero, every commit whose effective day lies before the cutoff joins one group whose `Value` is `SquashBaseline`.
- Otherwise every commit after the prefix whose effective day lies before the cutoff joins the group of its day, one group per day, so missed days fold separately.
  Effective days never fall along the chain, so each group is a contiguous run.
- `BoltSquashGroup` holds `Value` (the yyyy-mm-dd day or `baseline`), `Commits` (its commit count) and `Last` (its last commit).
- `BoltSquashPlan.Rest` holds the commits after the last group, in order.
- No group means nothing to do: `Groups` is empty and the caller rewrites nothing.

`SquashedChain` returns the chain the squash writes: `chain[:Kept]` unchanged, then one commit per group, then `Rest`.
A group's commit has an empty SHA, the tree, author and committer, each with name, email and date, of the group's `Last`, and the message `boltSquashMessage` writes:
`Fold <day> (<n> commits)\n\nLym-Bolt-Squash: <day>\n` for a day, and `Fold the board history (<n> commits)\n\nLym-Bolt-Squash: baseline\n` for the baseline.
The `Rest` commits keep every field but their SHA, which the rewrite changes since their parents change.

`CheckSquashedChain` compares a rebuilt chain with the read chain it was built from and returns an error naming the first mismatch, nil when none:
- the rebuilt chain's length is `Kept` plus the group count plus the `Rest` count;
- its first `Kept` commits carry the read chain's SHAs;
- its tip's tree equals the read tip's tree;
- each group commit's tree equals its group's `Last` tree;
- each commit after the groups carries the tree, message, author and committer, with their dates, of the `Rest` commit at its place;
- a baseline commit's effective day on the rebuilt chain, read through `EffectiveDays` as of now, is no earlier than its group's `Last` effective day on the read chain.
  The last check keeps a rewrite every Bolt can realign onto: the realign verdict moves a Bolt standing at a folded tip only when `ChainFoldsDay` over origin's chain folds the tip's day, and a baseline folds only the days up to its own.
  A baseline takes its `Last`'s committer date (D2), so a `Last` dated before its predecessor would give the baseline an earlier day than `Last` had; that rebuild is refused, and its error names the way forward card 5 words.
D3 aborts the squash on any error it returns, so nothing is pushed.

`fabriccore/doc.go`'s paragraph on the rules of the board branch's squashed history gains the fold rule and the check.

Tests, both in `internal/fabriccore/boltsquashday_test.go` (package `fabriccore_test`, tier0), built with `committedAt`:
- `TestPlanBoltSquash`, a table over a fixed now, asserting `Kept`, each group's `Value`, `Commits` and `Last.SHA`, the `Rest` SHAs, and the messages of `SquashedChain`'s group commits as literals. Rows:
  - `FirstRunFoldsEveryCommitBeforeTheCutoffIntoABaseline`;
  - `ALaterRunFoldsOneCommitPerDayAfterTheBaseline`;
  - `MissedDaysFoldSeparately`, three unfolded days before the cutoff giving three groups;
  - `ACommitDatedBeforeItsPredecessorFoldsWithItsPredecessorsDay`;
  - `AFutureDatedCommitHoldsNothingBack`, a future-dated commit after old ones, the old ones folding and the future one staying in `Rest`;
    the cap at today itself is pinned by `TestEffectiveDays`'s row `AFutureDateIsCappedAtToday`, since no fold tells a capped day from an uncapped one;
  - `NothingToFoldInsideTheWindow`, every commit inside the window, and `NothingNewToFoldAfterAFoldedPrefix`, both with no group.
- `TestCheckSquashedChain`, a table whose rebuilt input is `SquashedChain`'s output with one field changed per row, asserting nil or an error:
  `AFaithfulRebuildPasses`, `ATipTreeThatDiffersFails`, `AGroupTreeThatDiffersFails`, `ARestCommitWhoseCommitterDiffersFails`, `AKeptPrefixWithAnotherSHAFails`, `AChainOfAnotherLengthFails`,
  and `ABaselineDatedBeforeItsLastCommitsDayFails`, whose read chain's last folded commit is dated before its predecessor, so `SquashedChain`'s faithful output itself is refused.
  The check guards the force-push against a lossy rebuild, so its corners are rows.

Both tests add under 0.1 seconds to one tier0 run.

**ImpactSummary:** Six new exported and unexported pure symbols and two tests in `fabriccore`, plus one doc paragraph; no existing symbol or caller changes.

**Commit:** 2: Plan the fold of the board branch's history and check a rebuild against it
