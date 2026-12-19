---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `loomcli-pair-beam-git-cut` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F3` (MEDIUM): The goal's first change point, a per-package list of the git processes a tier1 run starts grouped by subcommand and by caller, is in neither the diff nor the change description, and no added entry drops it Fix: The parent chooses one of two ways. (a) Keep the point: the fixer adds to the change description, under its table, a short list per package of the after run's git processes grouped by subcommand and by calling function, taken from the census output the record's first added entry already allowed. It is unverified that that output is still on disk; if it is not, the list needs a census call on the final commit, which the record allows only for pairteardown. (b) Drop the point: the parent rules that the listing was a means of choosing the cuts and not a deliverable, and the fixer changes nothing.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): Running the beam's archive after the prime's over one hub copy masks the rule that a beam archives only its own pair, since an extra tag of root or r has the name the prime's archive already pushed Fix: Give each archive a hub copy of its own, as the base test's two subtests had. Move the setup of lines 39-56 into a local closure that copies beamHub, adds r (SkipPush) and v (OriginBranch reviewed), seeds r and v, commits v's note and the prime's owner-archive.txt, and returns the hub, its prime and its tips map. On the first copy, call archiveOwnerTips(prime, prime.WorktreeName) and assert the code origin's owner archive tags equal exactly the tags of r and root. On the second copy, call archiveOwnerTips(prime, "b") and assert they equal exactly the one tag of b. On both, assert the records origin holds no tag under the v prefix. Replace the comment at line 38 with one saying each archive runs over its own copy, so an extra tag of another pair shows. Unverified: that the test fails once archiveOwnerTips adds a pair of the prime to a beam's archive; the copy and the r and v adds cost a second time.
- `F2` (BLOCKING): The change acts on the study's template and fold recommendation for internal/pairteardown and internal/beamcli, but leaves the study's preamble outcome and its index entry unchanged, which PATTERN-research-preamble requires in the same change Fix: Append a clause to the yaml preamble's outcome in docs/research/test-git-call-sources.md, before its closing clause about internal/fabriccli: `loomcli-pair-beam-git-cut` built a primed pair template and folded hand-over, leftover and dobby run tests into broad flows over shared hub copies, a fall in each package's integration-test git processes from 3,452 to 2,448 in internal/pairteardown, from 2,598 to 1,855 in internal/beamcli and from 5,447 to 5,058 in internal/loomcli. Use the figures from _lym/landing/summary.md. Add the same clause to the Outcome line of the test-git-call-sources entry in docs/research/README.md (line 600). Keep status open and keep the outcome's opening word open in both, since cmd/lym/researchpreamble_test.go checks the index outcome against the report's status. Leave the rest of the report unchanged.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add loomcli-pair-beam-git-cut --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule loomcli-pair-beam-git-cut --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue loomcli-pair-beam-git-cut --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept loomcli-pair-beam-git-cut` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/loomcli-pair-beam-git-cut/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/loomcli-pair-beam-git-cut/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/loomcli-pair-beam-git-cut/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/loomcli-pair-beam-git-cut/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/loomcli-pair-beam-git-cut`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/loomcli-pair-beam-git-cut`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept loomcli-pair-beam-git-cut` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue loomcli-pair-beam-git-cut` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/loomcli-pair-beam-git-cut`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
