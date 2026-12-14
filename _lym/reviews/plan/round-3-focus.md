---
round: 3
focus:
  - "Card 8 (_lym/plan/08-release-install.md), the Install bullet: before the probe and before any installed file is written, are the fetched lym, lymfarm and plugin tar each compared with the digests in the signed manifest (decision record D1 and D6), and does a mismatch record nothing? Does a planned test reach a tampered part?"
  - "Card 4 and ExtractPluginTar: which bytes does it read before they are checked against the manifest, and can a tar entry name, a symlink entry or a non-regular entry make it write outside the target directory?"
  - "Cards 6 and 8, RunProbe and the probe verb: RunProbe runs a not-yet-accepted lym from the listener's working directory, the hub's anchor worktree (internal/gatecli/pair.go:570), and the root pre-run (cmd/lym/main.go:282, cmd/lym/stencilseed.go:51) seeds stencils and specs unless the command is annotated. Can probing a binary change the board, the pusher or any installed state before the verdict is known?"
  - "Card 9 (_lym/plan/09-listener-release.md), its tests: does any test stand in for lymrelease.RunProbe or lym quarry probe (PATTERN-test-stand-ins, PATTERN-test-speed), is the real RunProbe run against the envelope lym quarry probe prints, can each planned row reach what it asserts at its tier, and do the tier0 estimates on the card and in the overview's budget line agree?"
  - "Card 11 (_lym/plan/11-static-lym-build.md): the decision record's added entry on D2's container check asks the change description to name the command and image. contracts/stencils/landing/landing-template-describe.md limits which sources the Describe session reads. Does the card put both into one of those sources?"
  - "Card 9 and the lease path: newRelay admits a lease while a release fetch or install is under way, and decision record D7 says such a call runs locally. Do the cards carry D7 for a lease taken before the drain starts?"
  - "Card 9, an offer arriving on a new connection while an install runs: if it is dropped and the running probe then fails, does that connection still carry the release down cause?"
  - "Card 2, DiskTree: it hashes every entry in the plugin's cache version directory, where Claude Code may write .in_use/<pid> marker files while a session has the plugin loaded. Can such a file change the tree hash of the ly plugin so the machine holds no verified release? Skipping entries would depart from D1's wording, which is a choice for the parent."
---

The first five entries cover the places where the plan is expected to change.
The last three are open questions about behaviour against D1 and D7 that have not been raised as findings.
