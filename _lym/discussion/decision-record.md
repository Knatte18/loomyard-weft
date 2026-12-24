## Goal

```markdown
## Goal

Finish the pilot of `lym rewrite` with the operator, and end with the settings they approve for the rewrite of the whole repository.
You are the coordinator: the operator works with you in this pane.

Read `_bolt/_lym/specs/rewrite/rewrite-coordinator-spec.md` in full before anything else;
the path starts at the hub, the directory this worktree lies in.
It is your whole instruction for the rewrite, but for the scope and the settled points below.

## Settled with the operator in the first pilot, `rewrite-trial`

- The rounds are `short` and `long`, with no `doc` round, and test files are included.
- The focus: cut text that says how the code works, who calls it, how it can fail or what other packages do,
  and keep every fact a caller needs.
  The worker prompt now says this in its six points.
- The models: `haiku[medium]` for `short`, `sonnet[medium]` for `long`.
- The added cost of Haiku is fine as long as its peaks stay under 100k tokens of context.

The operator has not approved the `short` round, and `long` has never been run.
The first pilot restored `internal/termwindow` and `internal/friction`, so this one starts from the original text.

## Scope

Run each round as the coordinator text's pilot does: show the operator the diff,
and set right what they dislike until they approve the round.

1. **`short`** on `internal/termwindow`, `internal/friction` and one package none of the six points was written from.
   This is the first trial of point 6, on keeping a fact when a sentence that breaks a rule is cut.
   Look for the facts the first pilot lost:
   - `windowsTerminalArguments` is for WSL (`wsl.exe`);
   - `EnsureDir` only logs a failure;
   - `copyTempSuffix` keeps no note extension because a scan of notes passes over it.
2. **`long`** on `internal/termwindow`.
   Its model, effort, `--rate` and the six points are all untried there.
3. **The settings** for the whole repository: the focus, the model and effort of each round, and the `--rate`.
   Give them to the operator, and post the ones they approve to the parent orch.

The rewrite of the whole repository is a later task, which waits for this one and runs with no other run in flight.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-24): The short round is approved with try 3

Decision: The short round runs as try 3: haiku[medium] writes each block, and one fresh haiku[medium] reviewer per block puts back lost facts. The reviewer prompt takes the two changed lines the sampler proposed: a vague name counts only for outside programs, commands and the standard library, and a fact is lost also when another function states it. The sampler sets right the losses left in the three packages, commits them and starts the long pilot, which uses the same writer and reviewer.

Rationale: The operator asked for the variant of two Haikus, one that does the work and one that reviews, and on 2026-12-24, asked to approve try 3, told the orch to pass that on. Try 3 is the only try that kept the program names and ended without a false claim.

### Added after Discussion (parent, 2026-12-24): The long pilot also takes a full block and a large file

Decision: Before the operator is asked to approve the long round and the settings, the long pilot runs on two more blocks: one ordinary block packed near the 75000 target, and one file that would take a single writer past 100k tokens of context. The large file is divided among two or more haiku[medium] writers in sequence, each given its own line range of the file's comments, so that every writer stays under 100k; one fresh haiku[medium] reviewer, or one per range where the file needs it, follows. No Haiku worker is planned past 100k tokens.

Rationale: The long round has run on one small block only, and 389 files, 31 percent of the text, are too large for one writer. The settled limit of 100k tokens of context stands, a Haiku request above it costs five times as much, and a split by line range may keep the limit.

### Added after Discussion (parent, 2026-12-24): Files known to pass 100k go to one Sonnet, without a reviewer

Decision: A file whose reckoned context passes 100k tokens for a haiku[medium] writer goes to one sonnet[medium] worker alone, with no reviewer, in short and in long. This replaces the split of a large file among several Haiku writers in the entry 'The long pilot also takes a full block and a large file'; the rest of that entry stands. The long pilot tries its large file this way.

Rationale: The operator's decision in chat on 2026-12-24: when it is known that a file passes the 100k limit, use Sonnet alone, without a reviewer.

### Added after Discussion (parent, 2026-12-24): The long round and the settings are approved, with one Sonnet pass for large files

Decision: The operator approves long and the settings for the whole repository. Ordinary files, short and long: a haiku[medium] writer, then one fresh haiku[medium] reviewer per block, --target 75000 and --rate 3.1. Files that pass 100k tokens at that rate, about 25.8 KB: one sonnet[medium] worker alone, without a reviewer, that takes short and long in one pass over the file. The focus is the writer prompt as it stands. The sampler tries the one pass on one large file that no round has touched, and reports facts lost, peak context and cost beside the estimate for two rounds, before it posts the final settings.

Rationale: The operator's choice in chat on 2026-12-24. One pass reads and rewrites a large file once in place of twice, and the Sonnet worker peaked at 60k tokens in long, so there is room for both.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
