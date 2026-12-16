## Goal

```markdown
## Seen

`lym reed attach --help` boots the hub's reed session and execs `tmux attach` instead of printing help
(lyt sandbox trial `area-trial-lyt`, report `docs/research/area-trial-lyt.md`).

## Idea

`--help` on `lym reed attach` prints the verb's help and starts nothing, as on every other verb.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-16): No bug fixed for --help; attach refuses positional words instead

Decision: 'lym reed attach --help' already prints help, so this run makes no change for it. It instead makes 'lym reed attach' refuse any positional word, such as 'help' or a word after '--', with a usage error before it boots or attaches anything, pinned by one test row in cmd/lym/exitcode_test.go that fails first. It also corrects the false line in docs/research/area-trial-lyt.md that says --help boots the session, saying the reported attach was most likely the operator's own client.

Rationale: The writer showed the reported bug does not reproduce, but 'reed attach help' and 'reed attach -- --help' do get past help and attach, which is the same harm the entry names. A small real fix beats closing with no change, and the trial report should not keep a false finding.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - webster-suite-passes-word-to-reed-attach (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
