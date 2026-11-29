---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed change alone leaves the failed-post episode open after a successful read, so a later refusal that fails to post would log only at Debug. A successful read now ends that episode too, and a post that fails after such a read counts nothing."
  - id: F2
    disposition: fixed-differently
    reason: "The proposed test asserts only after the watch post, which posts the refusal itself, so it passed with the listing read removed. The test now also asserts the refusal alone after the two listings, before the watch post."
  - id: F3
    disposition: fixed
---

## What changed

- F1, `internal/beamcli/dobbydeps.go`: `runAutonomyStamps` gains `failedPosts`, a `logger.EpisodeSet`.
  A failing post warns once per episode, and a successful post or read of the run ends the episode.
  The retry is unchanged, and `tellRefusal`'s doc comment states the rule.
- F2, `internal/beamcli/dobbynoticestamp_integration_test.go`: the listing test lists twice, asserts the one refusal, posts a watch line, and asserts the refusal followed by the stamped line.
- F3, `_lym/landing/summary.md`: both "every tick" claims are corrected, and the section texts follow the F1 and F2 changes.
  `internal/beamcli/doc.go` said the level is read for runs listed "on its tick", and now says whenever the dobby lists its runs.
  `lym loom validate-description` passes.

`lym gate test --tier 0 --tier 1 ./internal/beamcli` passes after the last change.
With the listing read removed, `TestHubDobbyDeps_RunListingPostsARefusedAutonomy` fails on the assertion that follows the listings.

## Self-check

- fix-code-correctness, LOW: a post failing after a successful read opens a stale failure episode — fixed as proposed.
- fix-consistency, LOW: the same defect, merged with the line above — fixed as proposed.
- fix-proposal, BLOCKING: the F2 test passes with the listing read removed — fixed as proposed.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
