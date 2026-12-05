---
round: 1
focus:
  - "internal/gatecli/build.go `runBuild`: with `buildDone` now set only after the shell starts, does every return path before that point leave the build to run again, and does any path after it (context cancel, memory-cap kill, timeout) still mark it done and block later tiers as before?"
  - "internal/gatecli/run.go callers of `runBuild` and `buildDone`: can a refused build now run twice in one call, or loop, where the old early mark stopped it? Check `rerunOnLocalSlots` and `runListed` against the new test."
  - "internal/gatecli/budget_test.go new test: does it fail on the pre-fix code (the second tier ran no build) and exercise the changed path through `rerunOnLocalSlots` then `runListed`? Check it against the test-economy bullet, and for fixture leaks or a non-POSIX skip gap."
  - "internal/farmserve/handoff.go `answerHandoff`: `handoff.Slots > s.opts.Slots` replaces `Slots > 0 && Slots != own`. Is a handoff naming no count (0) still joined, and does a server whose own count is smaller drain exactly once for a larger one without a drain loop between two hubs?"
  - "internal/gatecli/farmssh.go `offersSlots` and `startFarmOverSSH`: `farm.Slots >= slots` against every caller. Does a connected farm that offers more now suppress a start in a case that needs one (the zero-count case, a farm reporting 0 slots, a stale record)? Does the background auto-start caller agree with the explicit start?"
  - "Decision record Idea, second bullet: the diff keeps one server whose count does not flip by using the larger count. Confirm `pair` output says which value holds, in the text line and the returned `farm_slots` key, and that the wording is accurate (the `kill <pid>` as root advice; the zero-count line)."
  - "internal/gatecli/pair.go output: a new `farm_slots` key in the pair result and a changed printed block. Does any reader of that output (tests, other commands, docs) break or need the key? Check the change description's `two-way` Door and `farm` Blast radius against the diff, including the handoff behavior change between differing binary versions."
  - "internal/farmserve/handoff_integration_linux_test.go and internal/gatecli/farm_test.go: do the changed rows still check what their names say, with no assertion loosened? Check the join case (`2` first, `1` second) and drain case (`1` first, `2` second) for tautology or overlap with `TestOffersSlots`."
  - "docs/gate-farm.md and the changed doc comments (cmd/lymfarm/main.go, farmserve/doc.go, gatecli/doc.go, farmdoc.go, farmwire/messages.go): do they match the new behavior, name no tooling that wrote the change, and leave no stale 'another slot count' wording elsewhere in the repository (grep for it)?"
  - "Commit trailers: check each `Root-Cause:` trailer names the defect its diff removes, and that the change description's claims, including the 'before the fix the second tier ran its command' claim, are borne out by the diff."
---

Seeded from the decision record's two seen items and the committed diff over the review base.
The first commit fixes the build mark; the second changes the farm server's slot rule, the hub-side `offersSlots` and the `pair` output.
