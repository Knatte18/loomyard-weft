# Review a branch origin holds in a pair and a session of its own

`lym review <branch|pull request number>` replaces `lym pr review` and `lym pr remove`.
It files and releases a sampler task over a branch origin already holds, with or without a pull request.
The review agent now runs as the sampler's agent in the pair's own reed session, reached with `lym reed attach` from the pair,
not as a window beside the prime's orchestrator.
A branch with no pull request can be reviewed too, which `lym pr review` could not do.

## What changes

- A board task carries two new fields, `origin_branch` and `review_pull_request`.
  A task with `origin_branch` must run the sampler recipe, and a project may carry neither field.
  A name that git could read as an option, or that holds whitespace, is refused.
- `internal/reviewtask` (new, replacing `internal/prreview`) and `internal/reviewcli` (new, replacing `internal/prcli`) file the task.
  A pull request number is read from GitHub and refused when the pull request is closed, merged or from a fork.
  A branch is refused when origin lacks it, when the hub holds a local copy of it, or when the slug is taken.
  The slug defaults to the branch name's last segment, made fit for a slug; `--slug` overrides it.
  A pull request's title and description go into the task body, quoted and marked as the author's text, not an instruction.
  A branch whose name is all digits is written `refs/heads/<name>`.
- The pair is made through `fabricengine.AddOptions.OriginBranch`.
  Its code branch tracks origin's branch at its tip and forks nothing.
  Its records branch is forked from the hub's own.
  The pair's origin record carries a review mark, and nothing of the pair is ever pushed.
  No run pusher starts for it, and the coalesced push, the owner archive and the handover skip it.
- Removal of a review pair is local whatever the request asks, with the records kept under a local set-aside tag.
  A landed or forced removal of one goes over its uncommitted paths, which a local snapshot tag keeps.
  A review record in the run's durable directory lets `pairteardown.IsReview` still answer once the pair and the board entry are gone.
- The dobby starts a review ahead of the release queue and counts it against no run slot (`beam.max_runs`, `beam.hub_max_runs`).
- The dobby keeps the pair while origin holds the branch or the pull request is open, and removes it locally once neither holds.
  The Sampler-Session row reads this every five minutes, stops its session and ends when the subject is gone.
  A failed read of origin or GitHub is an error, never a no, so no pair is removed on a guess.
- `sampler.land` is a new key of `sampler.yaml`, and `Describe`, `PR-Review` and `Finalize` carry it as their entry gate in `sampler-recipe.yaml`.
  The value a layer writes is never read: lym answers it itself, off in a review pair and on anywhere else.
  A review run therefore ends at the skipped `Finalize`, and lands nothing on another author's branch.
- The Code-Review perch stays off by default, and a profile for review tasks may turn it on.
  With it on, it reviews the diff from the merge base with origin's default branch, fetched fresh, to the branch's tip, against the task body.
- The review task is a plain pair and no beam.
- `lym pr` and its subcommands, `internal/prreview` with its pair, its record and its window, and the orphan notice's `lym pr remove` way forward are gone.
  `PATTERN-pair-remote`, `docs/overview.md` and the glossary follow.

## To check by hand

- No real GitHub run was made of `lym review <number>` end to end; the unit and integration tests read recorded pull-request fixtures.
  Run `lym review <number>` for an open pull request, attach with `lym reed attach` from the pair, and confirm the pair's origin record and that nothing reaches the author's branch.
- A review pair made by `lym pr review` before this lands carries no review mark.
  After this lands, the dobby removes it as an ordinary orphan pair, which pushes owner archive tags of its code and records tips,
  its uncommitted files committed onto them, and pushes its records branch to origin under the author's records-branch name.
  Remove each such pair with `lym pr remove <number>` before installing this, since that verb is gone afterwards.
- A review halted at any row keeps its pair after its branch and pull request are gone, until the operator resumes it, which ends it through the subject-gone check, or cancels it.
  The teardown of such a pair is left to follow-up work; a halted review is not torn down on its own.
- `internal/loomcli/samplerwiring.go`: the `land` key is declared as `samplerengine.LandKey` and used from both places; check that no literal `"land"` is left in non-test code.
- `internal/reviewtask/head_test.go`: the standing read is driven through the real origin read in `file_integration_test.go`; check that no hand-written stand-in of `Standing.OnOrigin` remains.

## Merge danger

**Door:** one-way
**Blast radius:** pairteardown
