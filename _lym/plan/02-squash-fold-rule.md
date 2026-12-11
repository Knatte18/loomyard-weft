# Card 2 — squash-fold-rule

**Create:**
- `plan:internal/fabriccore#BoltSquashGroup` -> `type BoltSquashGroup struct`
- `plan:internal/fabriccore#BoltSquashPlan` -> `type BoltSquashPlan struct`
- `plan:internal/fabriccore#PlanBoltSquash` -> `func PlanBoltSquash(chain []ChainCommit, now time.Time) BoltSquashPlan`
- `plan:internal/fabriccore#boltSquashMessage` -> `func boltSquashMessage(group BoltSquashGroup) string`
- `plan:internal/fabriccore#SquashedChain` -> `func SquashedChain(chain []ChainCommit, plan BoltSquashPlan) []ChainCommit`
- `plan:internal/fabriccore#CheckSquashedChain` -> `func CheckSquashedChain(read, rebuilt []ChainCommit, plan BoltSquashPlan, now time.Time) error`
- `plan:internal/fabriccore#ErrBoltSquashBaselineSkew` -> `var ErrBoltSquashBaselineSkew = errors.New("a baseline would take an earlier day than its last commit")`
- `plan:internal/fabriccore#BoltSquashFacts` -> `type BoltSquashFacts struct`
- `plan:internal/fabriccore#BoltSquashEnd` -> `type BoltSquashEnd struct`
- `plan:internal/fabriccore#BoltSquashRule` -> `func BoltSquashRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#BoltSquashVerdict` -> `func BoltSquashVerdict(snapshot Snapshot) BoltSquashEnd`
- `plan:internal/fabriccore#OutcomeLeaseRejected` -> `const OutcomeLeaseRejected OutcomeClass = "lease_rejected"`
- `plan:internal/fabriccore#ActionBoltSquashImport` -> `const ActionBoltSquashImport ActionKind = "bolt_squash_import"`
- `plan:internal/fabriccore#ActionBoltSquashOwedPush` -> `const ActionBoltSquashOwedPush ActionKind = "bolt_squash_owed_push"`
- `plan:internal/fabriccore#ActionBoltSquashPush` -> `const ActionBoltSquashPush ActionKind = "bolt_squash_push"`
- `plan:internal/fabriccore_test#TestPlanBoltSquash` -> `func TestPlanBoltSquash(t *testing.T)`
- `plan:internal/fabriccore_test#TestCheckSquashedChain` -> `func TestCheckSquashedChain(t *testing.T)`
- `plan:internal/fabriccore_test#TestBoltSquashRule` -> `func TestBoltSquashRule(t *testing.T)`

**Edit:**
- `internal/fabriccore#Snapshot`
- `internal/fabriccore#Action`

**Extends:**
- `internal/fabriccore/doc.go`

**Uses:**
- `internal/fabriccore#ChainCommit`
- `internal/fabriccore#EffectiveDays`
- `internal/fabriccore#SquashTrailer`
- `internal/fabriccore#SquashBaseline`
- `internal/fabriccore#ActionBoardPull`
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
  A baseline takes its `Last`'s committer date (D2), so a `Last` dated before its predecessor would give the baseline an earlier day than `Last` had; that rebuild is refused with `ErrBoltSquashBaselineSkew`.
  Its error names only the mismatch, the baseline's day and its `Last`'s day, and the rule matches the sentinel with `errors.Is` to word the way forward, which the quiet board meets again until a newer commit crosses the cutoff.
D3 aborts the squash on any error it returns, so nothing is pushed.

`BoltSquashRule` is the squash verb's rule, in `internal/fabriccore/boltsquash.go`, and `BoltSquashVerdict` reads how an attempt ended, as `BoltPullRule` and `BoltPullVerdict` do for the Bolt pull.
`Snapshot` gains the field `BoltSquash BoltSquashFacts`.
`BoltSquashFacts` holds the sync switches (skip-git, skip-push), the rendered switch key, `now`, the board checkout's path, and for the pure reads their read flag and error:
the local tip and the upstream tip, the read chain, the rebuilt chain read back, and the import's new tip.
The owed push, the pull, the import, the leased push and the closing pull are actions, so the facts hold none of their flags or errors: the rule reads each result from `snapshot.Outcomes`, as `BoltPullVerdict` reads `ranKind`.
`Action` gains the fields the new action kinds carry: the import's chain to write and the kept prefix's last commit, and the push's read tip and new tip; the owed push and both pulls use the existing `Path`, set to the board path from the facts.
The rule answers one phase at a time, asking for the next field or listing an action, and ends on an empty answer:
- a held skip switch asks for nothing and ends the attempt as failed, naming the switch and that nothing was read or pushed;
- it lists one `ActionBoltSquashOwedPush` first, with `Path` set to the board path, and a failed one ends the attempt as failed with that outcome's error;
- it then lists `ActionBoardPull` with `Path` set to the board path, and a pull outcome whose `Produced.Pulled` holds a `Skip` or an `Err` ends the attempt as failed with the error or the skip's detail;
- two different tips end it as failed, naming both and that a later attempt pushes and pulls again;
- `PlanBoltSquash` with no group ends it as nothing to fold;
- otherwise it lists one `ActionBoltSquashImport`, a failed import ends it as failed, and the rebuilt chain read back goes through `CheckSquashedChain`, whose error ends it as failed, with the switch-off way forward and a bug note, or with `ErrBoltSquashBaselineSkew`'s own way forward, that nothing was pushed and the squash holds until a commit newer than the skewed one ages past the cutoff;
- then it lists one `ActionBoltSquashPush`, whose lease rejection (class `OutcomeLeaseRejected`) ends it as lease refused and whose failure of any other class ends it as refused, with the way forward that origin accept a leased force-push of the board ref or the switch be turned off;
- once the push has landed it lists a second `ActionBoardPull`, the closing pull, told from the first by the push outcome already in the snapshot; a landed push ends the attempt as squashed, whatever the closing pull answers, and the closing pull's `Produced.Pulled` error or skip is kept for the caller to return.

`BoltSquashEnd` holds the outcome, one of the five strings `squashed`, `nothing to fold`, `lease refused`, `refused` and `failed`, the plan, and the error.
The core words each way forward itself and never sees a git error: the engine's runners report each action's class.

`fabriccore/doc.go`'s paragraph on the rules of the board branch's squashed history gains the fold rule, the check and the verb's rule.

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
  and `ABaselineDatedBeforeItsLastCommitsDayFails`, whose read chain's last folded commit is dated before its predecessor, so `SquashedChain`'s faithful output itself is refused;
  that row asserts `errors.Is(err, ErrBoltSquashBaselineSkew)`.
  The check guards the force-push against a lossy rebuild, so its corners are rows.
- `TestBoltSquashRule`, in `internal/fabriccore/boltsquash_test.go` (package `fabriccore_test`, tier0), a table over snapshots built by hand, asserting the answer's action kinds and the verdict's outcome and error text.
  It has one row per outcome the rule decides:
  `AHeldSkipSwitchFailsNamingTheSwitch`, `AFailedOwedPushFails`, `ASkippedPullFails`, `AClosingPullIsListedOnlyAfterTheLandedPush`, `DifferentTipsFail`, `NothingToFoldEndsTheAttempt`,
  `AFailedImportFails`, `ARebuildTheCheckRefusesFailsWithTheSwitchOffWayForward`, `ABaselineSkewFailsWithItsOwnWayForward`,
  `ALeaseRejectedPushIsLeaseRefused`, `APushOfAnyOtherFailedClassIsRefused`, and `ALandedPushIsSquashedWhateverTheClosingPullAnswers`.
  The rule decides what the force-push may do, so its corners are rows.

The three tests add under 0.1 seconds to one tier0 run.

**ImpactSummary:** New pure symbols, a new action-kind pair and three tests in `fabriccore`, plus one doc paragraph; `Snapshot` and `Action` gain fields, and no existing symbol or caller changes.

**Commit:** 2: Plan the fold of the board branch's history and check a rebuild against it
