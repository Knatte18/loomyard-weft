```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix change set for consistency with its sibling cards and cross-references, through the fix-consistency lens.

Most cross-references agree.
- **`gatecli/doc.go`:** it left the Uses of cards 1, 3, 4, 5, 6 and 7 and moved to card 8's Edit, and card 10's Uses is still valid because card 10 comes after card 8.
- **`State.DownReason`:** card 4 edits it, card 6 no longer uses it, and card 8 edits it.
- **Card 4/7 test steps:** card 7's `TestFarmPair` step is now self-contained and starts no server, so it no longer depends on card 4's step.
- **Setup-script wording:** card 2's sentence on an older operator `lym` matches card 3's exit-2 branch.
- **Own-user offers:** the overview, card 2 and card 12 agree on how an own-user offer is treated.

Three findings remain, all LOW:

1. **LOW — `00-overview.md`, "Decision: mid-plan farms".**
   - The rationale says "The tests of every card start farm servers directly, so each card's gate passes on its own."
   - Card 4's `TestFarmPair` step now starts no server; it checks the recorded `start` word and handoff.
   - Card 7's step starts none either.
   - Only card 1's test (via `lymbin.StartFarm`) and card 12's still do.
   - The sentence is now false as written.
   - The cards' gates still pass alone, so it only needs rewording.

2. **LOW — `11-relay-key-line.md`, new `Dirs.Path` and `linkLine(lym, path, peer)`.**
   - The card doesn't say what an empty `Path` does.
   - Card 2's `Dirs.Lym` states its empty case ("empty writes no script"), and card 11's new field has no such sentence.
   - The `PATH=<path>` prefix in the line is unconditional in the Intent, so a `Dirs` built by hand with an empty `Path` would produce `PATH= <lym> …`.
   - Add one sentence: an empty `Path` omits the prefix, or the line always carries it and the harness sets it.

3. **LOW — `04-start-word.md`, Edit entries for `internal/testkit/lymbin/lymbin.go` and `internal/testkit/lymbin/farm_linux.go`.**
   - The card's Intent no longer mentions any lymbin change.
   - The removed `unshare` text ("gives the server the namespaces `lymbin.StartFarm` gives one") was the only visible reason for those edits.
   - If they existed to support that step, they are now orphaned.
   - I did not check what else in the card justifies them, so I'm marking it unverified.

Tool calls made: none, because my context already held every file I needed.

Throwaway repositories created: none.
