## Goal

```markdown
Two landings close together on `main` make the first one's deploy fail.

Run `farm-keep-runs-on-septim` landed as 2ac5ac4ff, and its Land row's deploy built and installed lym at that commit.
While its release gate ran, `fixture-pair-add-cheap` landed 09fd48822 on top.
The release step then compared the installed lym's revision with the prime's new HEAD and refused:

`deploy: lym is installed and no release is written: the installed lym is stamped with revision "2ac5ac4ff…", not with the commit 09fd48822… being released`

The Land row halted, although the next landing's deploy releases a tree that holds the first one's commit.

## Expected

A deploy releases the commit it built, or the Land row passes when a later landing's deploy already covers its commit, and two landings' deploys never run over each other.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - head-move-before-stamp-still-halts-land-row (class scope, severity MEDIUM, open in rounds 1)
  - release-gate-tests-moved-tree (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
