---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `claude-numbered-accounts` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`:

- `circling`: the judge found no progress on recurring gating findings, or a design-wrong finding returned after a continue.
- `budget`: the budget is spent and the round cannot settle as an accept by itself:
  BLOCKING findings are still open, the round's live gate is red, or the soft-cap rule could not read its inputs.
  The detail below, when present, names which.
  A round whose review also holds `decision`-class findings reaches this cause when such BLOCKING findings are open,
  and its detail names those findings.
- `hard-cap`: the round is at or past the perch's hard cap with a design-wrong finding still open, or a continue was recorded there.
- `decision`: the round's review holds a finding the review cannot settle itself.
- `stalemate`: the review target stayed unchanged for the configured number of rounds in a row.

### Decision findings

Each finding below is a question the review could not settle itself.
Where an arbiter runs, it settles each finding the board entry and the decision record answer before the parent sees it.
Settle each remaining finding yourself when it is a run-level call, and put it to the operator only when it is a design question, unless a recorded operator decision answers it.

- `F4` (LOW): A session the env module points at a directory that is neither ~/.claude nor a registered number's directory runs `claude statusline 'default'`. Its usage reading then overwrites usage/default.json and its line shows default:, though the added entry records a reading as default's only for a session on default. Fix: Two choices. (a) Accept it: keep the code, and reword the change description's bullet "A session on an unregistered directory" in _lym/landing/summary.md to say that this session's reading overwrites default's. (b) Build a non-recording form: have statusLineAccount return a reserved label for a launched record whose Account is empty, and have RecordStatusLine show that label's line without calling writeUsage. Then change the AnEnvModuleDirectoryNoAccountNamesShowsDefault row in accountenv_test.go to want that label.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The Goal's D4 point asks the transcript search to cover the account.json config_dir of a session launched before this change, and the diff does not build it, so a pre-deploy session on a named account's directory such as ~/.claude-work is no longer found by CarryTranscript, CheckResume, the live readers or LocateSessions. Fix: In internal/shuttleengine/claudeengine/transcriptread.go addAccountConfigDirs, also hand add the directory of every session launched before this change. The engine holds no run-directory root (the Claude struct in claudeengine.go has no run_dir field, and knownConfigDirs gets no run directory), so the account.json files are out of its reach as the code stands. Before this change a launch's account.json config_dir was one of the old claude.accounts entries' config_dir, the env module's CLAUDE_CONFIG_DIR or ~/.claude, and the last two are still searched. So read the retired claude.accounts list's config_dir values from the machine layer, which checkAccountLayers in accountconfig.go already unmarshals: expand a leading ~/ against home, and add each one in addAccountConfigDirs. Leave the launch's own reading of the retired keys as absent unchanged. Add a TestLocateSessions row in transcriptread_test.go with a machine file holding `accounts: [{name: work, config_dir: HOME/.claude-work, weight: 1}]` beside `registered_accounts: {1: {}}` and a session written under HOME/.claude-work, and want that session found. Then drop the change description's design bullet "The transcript search does not read account.json" from _lym/landing/summary.md, or reword it to the new behaviour. Unverified: whether the darn-side reader of a run directory could hand account.json to the engine instead; that path was not read.
- `F2` (BLOCKING): The beam key account is declared in runprofile rather than in beamsetting, whose package doc says every package takes a beam key's name from there. The account values default and auto are each declared twice, as boardengine.AccountDefault/AccountAuto and as claudeengine's defaultAccountName/autoAccountName. Both break PATTERN-code-conventions' named-constants rule, one named constant declared once and referenced everywhere. Fix: In internal/beamsetting/beamsetting.go, which imports nothing, declare AccountKey = "account", AccountDefault = "default" and AccountAuto = "auto", each with a doc comment. Leave TaskKeys unchanged, since account is no beam.yaml key yet. In internal/runprofile/runprofile.go, delete AccountSettingKey and use beamsetting.AccountKey in RefuseAccountSetting; runprofile already imports beamsetting. In internal/boardengine/task.go, delete the AccountDefault/AccountAuto const block and use beamsetting.AccountDefault and beamsetting.AccountAuto in CheckAccount and the Account field's comment, adding the import. Change internal/boardcli/runsettings.go accountText's references from boardengine.AccountDefault/AccountAuto to the beamsetting names. In internal/shuttleengine/claudeengine/accountconfig.go, delete defaultAccountName and autoAccountName and use beamsetting.AccountDefault and beamsetting.AccountAuto at every use (accountenv.go, accountverbs.go and the tests that name defaultAccountName). Unverified: that no import cycle arises from claudeengine or boardengine importing beamsetting; beamsetting.go shows no import block.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the task's `beam.autonomy` is `full`, or cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so no decision enters the record, and `lym loom decision add` refuses.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
File every other call as a board note for a new task with `lym board upsert` and kind note.
Then record the segment's outcome with exactly one of:

- `lym loom circling continue claude-numbered-accounts --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept claude-numbered-accounts` to proceed

Then resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/claude-numbered-accounts/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/claude-numbered-accounts/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/claude-numbered-accounts/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/claude-numbered-accounts/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/claude-numbered-accounts`.

## What to do

Settle the question only when a recorded operator decision answers the envelope's question directly.
A recorded operator decision is one of:

- A passage of the task's board entry that the entry marks as an operator decision with a date, as `Operator decision (<date>)` does.
- A board note whose body states that it records an operator decision.
- A decision-record entry added with `--by operator` that is already in the committed decision record when the escalation arrives.
- A Discussion answer that the support log's `## Interview` shows the operator gave.

These never count: an `Idea` or agent-suggestion passage, an operator view not marked as a decision, a decision-record entry added with `--by arbiter` or `--by parent`, a writer's auto-pick, and an `## Auto-mode assumptions` entry.
`--by` is an unverified label, since only `--by arbiter` is restricted, so a `--by operator` entry counts only when it was in the committed decision record before the escalation.
Never settle a question whose answer widens the task's scope, and never accept over an open design-wrong finding unless a recorded operator decision covers that finding.
At cause `budget`, decide nothing: report back to your parent session what the cause names,
which the parent settles by accepting the round or ordering another one.

When a recorded operator decision answers the question:

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add claude-numbered-accounts --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/claude-numbered-accounts`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept claude-numbered-accounts` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue claude-numbered-accounts` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/claude-numbered-accounts`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
