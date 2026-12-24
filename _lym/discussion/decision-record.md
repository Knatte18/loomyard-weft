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

### Added after Discussion (parent, 2026-12-24): This run puts the approved settings into lym rewrite

Decision: The run also changes lym rewrite itself, in place of the follow-up task rewrite-block-reviewer. (1) The writer and reviewer prompts of _lym/rewrite become the stencils of lym rewrite. (2) lym rewrite divide sends a file whose reckoned context passes 100k tokens on haiku[medium] to one sonnet[medium] worker alone, in a block of its own, with no reviewer, and that worker takes short and long in one pass, so no other round plans the file again. Large and ordinary blocks stand in the same plan, and divide prints each block's model and whether it takes a reviewer. (3) The defaults of short and long for ordinary files are haiku[medium], a target of 75000 tokens and a rate of 3.1 tokens per byte. (4) The coordinator and lead texts start one fresh haiku[medium] reviewer per ordinary block after its worker, and lym rewrite check judges the text after the reviewer. (5) The tests and docs that name the changed behaviour follow. One fresh subagent reviews the code change before the run ends, since the run's code review is off.

Rationale: The operator asked on 2026-12-24 whether the sampler can do the tuning directly. It has the prompts and the measurements at hand, and the code is small, so a separate task would only read them again.

### Added after Discussion (parent, 2026-12-24): The rewrite sets right only false claims and lost warnings

Decision: In a rewrite, the coordinator sets right by hand only a claim the code does not bear out and a lost warning about what must not be done, with its reason. Other small lost facts are left as they are, neither searched for nor counted as errors that make an area run again. The coordinator text says so. The writer and reviewer prompts keep their rules on facts.

Rationale: The operator said on 2026-12-24 that not every fact has to be kept, and approved this rule. A small fact can be read from the code or found in git; a false claim or a lost warning can lead someone wrong.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
