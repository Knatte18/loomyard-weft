## Goal

```markdown
## Operator decision (2026-12-26)

The background files under `pattern/` are far longer than they need to be.
Shorten them, and rewrite them to the current scribe rules in the same pass.
It is too much for one agent, so the writer divides the work among subagents.

## Seen

The tracked pattern text grew from about 220 KB to about 410 KB in a month.
`PATTERN.md` has a hard cap, `MaxOverviewBytes` in `internal/pattern/check.go`; the background files have none.
`PATTERN-test-speed.md` is 36 KB and explains how the gate works, key by key.
`PATTERN-lym-files.md` is 20 KB and lists nearly every directory and cache file, which the code names already.

## What a background file keeps

- The rule, and when it applies.
- Why it exists, where the reason is not plain from the rule.
- Its exceptions and its bounds: what the check does not catch.
- The test or lint that enforces it, or that review alone holds it.

Everything else goes: how a mechanism works inside, lists of current files, directories, callers or keys,
and what another pattern file, a contract or a `doc.go` already says.
Text that a reader of the code needs and that stands nowhere else moves to the `doc.go` of the package it describes.

## Rules for the work

- No rule, exception or bound is lost or changed in meaning. Shortening is no occasion to change a rule.
- Check each kept statement against the code. Where the two differ, the text follows the code when the code is plainly right;
  otherwise leave the text and name the case in the change description.
- Every text follows `scribe:prose`; Go comments follow `scribe:code-quality` and `scribe:golang-code` too.
- Entry names stay, and so do file names. Search for links to a heading before removing or renaming it.
- Review the entries of `PATTERN.md` under the same rules.

## How to divide it

- The writer coordinates and rewrites no block itself. `lym rewrite divide doc --include pattern` can make the blocks.
- Each file belongs to one subagent, which loads the scribe skills above before it starts.
- A subagent never edits a `doc.go`: it reports what should move and where, and the writer settles those edits,
  since several pattern files may point at the same package.
- A subagent that has not written a file compares its old and new text, and lists any rule, exception or bound that is gone.
  The writer has each one restored.

## The cap

Add a size cap for one background file to the format check in `internal/pattern`, beside the overview's cap,
with a message that names the file, its size and the way forward.
Set it a little above the longest file after the rewrite, and at 12 KB at most.
Every file passes it when the task lands, so it needs no list of exceptions.

## Report

The change description gives the total size before and after, the cap, and each place where text and code differed.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - daemon-wakeups-backoff-new-exceptions (class scope, severity MEDIUM, open in rounds 1)
  - peer-join-lost-admission-rules (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
