## Goal

```markdown
## Wanted (operator, 2026-12-23)

A repository's docstrings, comments and doc files are rewritten as a whole when its writing rules change.
The operator does this in several repositories that run lym, so lym gets a small tool for it.
This task builds the tool and rewrites nothing.

An earlier design of about 11,000 lines in five tasks was thrown away as far too large, with far too many tests.
The earlier rewrite, `comment-cleanup`, used a script that divided the files, and agents did the rest by instruction.
Keep to that shape.

## Size

- At most 1,500 changed lines in all, tests and instruction texts included.
  When the work is heading past that, stop and ask the parent what to drop; never build on.
- Two tests: one broad flow (tier1) through `new`, `divide` and `check`, and one table test (tier0) of the comments-only check.
  A finding that asks for more tests, more checks or handling of a rare case is out of scope.

## Three commands

`lym rewrite new` puts one draft task with recipe `sampler` on the board, its body from a stencil, and never releases it.
The hub's orch runs it when the operator asks for a rewrite; the operator never has to type it.
The orch role gets one sentence that says so, and that the release waits for the operator's word.

`lym rewrite divide` is the script of the earlier rewrite, built in:

- It takes a round, `short`, `long` or `doc`, include and exclude paths, a model with effort, and a context target.
- Defaults: `short` is comment blocks of at most 5 lines, on `haiku[medium]` at 75,000 tokens;
  `long` is longer blocks and missing docstrings, on `sonnet[medium]` at 200,000; `doc` is doc files, on `sonnet[medium]` at 200,000.
- It sizes a block by the bytes of its files, at 1.25 tokens per byte above a start of 20,000 tokens, and a flag changes the rate after the pilot.
- A file stands in one block per round, and rounds run one after another, so two workers never hold one file.
- It groups neighbouring blocks into areas, one per lead, and leaves out generated files.
- It writes the plan to one file and prints, per block, the prompt, model and effort for its worker.

`lym rewrite check <block>` reads a finished block and prints pass or the reasons it fails:

- the worker's transcript shows the block's model and effort on every message, and its skills loaded before the first edit;
- every file of the block was read;
- only comments and docstrings changed in its source files, against `HEAD`.
  Go uses the standard scanner; C#, Python, TypeScript and Rust share one walk over the tree-sitter grammars already in `go.mod`.
  Directive comments, such as `//go:build` and `# noqa`, count as code.

It changes, restores and commits nothing.
It prints the worker's peak context, so that the coordinator can set a better rate.
Reads of a transcript go through shuttle's interface.

## Instructions, not code

The task body points to one shipped text for the coordinator, which says:

- Agree with the operator on what the rewrite covers, its focus, and the model and effort of each round.
  The operator can say "sonnet on everything", or Opus on large doc files.
- Run a pilot of a few blocks per round with the operator, and repeat it until the operator approves.
  Start no lead before that.
- Start leads with `lym shuttle run`, `sonnet[medium]`, 6 at once by default, each with up to 20 workers at once and one area.
- Every agent, coordinator and leads included, loads scribe's skills:
  `scribe:prose` for doc files, and `scribe:code-quality` and the hub's `language.skills` besides for source files.
- A worker edits only its block's comments, changes no code, runs no git command that writes, and reports a comment the code contradicts.
- A lead runs `lym rewrite check` on each finished block.
  A block that fails, or whose worker died, has its files put back and runs again; after two failures it goes to the coordinator.
- The coordinator commits an area once its lead is done and a fresh checker has read a random sample of it.
  An area with many errors runs again.
- Merge the parent in with the ordinary `lym fabric merge-in`, between areas.
- Run the gate at the end. There is no Code-Review: far too much changes.

## Done when

- The two tests pass.
- `docs/overview.md` lists the module.
- The change description states the changed lines, production and tests apart.
```

## Scope

## Decisions

### Added after Discussion (operator, 2026-12-23): Agents sort out a crashed or failed block, without a procedure

Decision: What to do with a block that fails the check, or whose agent crashed, is the judgment of the lead and the coordinator: they read what the agent got done and go on from there. The coordinator text gives no procedure for it, and lym holds no code for it. This replaces the line of the entry that has the files put back and the block run again.

Rationale: The operator said on 2026-12-23 that this happened in the last rewrite and went fine: the agents find out quickly what a crashed agent did, and the whole rewrite is orchestrated by an agent, not by lym.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - merge-in-step-lacks-branch-and-precondition (class design, severity MEDIUM, open in rounds 1)
  - unrun-tree-sitter-link-test-not-named (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
