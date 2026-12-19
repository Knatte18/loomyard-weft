```yaml
lens: board-scope
outcome: reported
```

Task: board-scope lens review of the test-cut-dobby-batten decision record and support log.

**Findings**

1. MEDIUM, class `decision`: D8 and the Scope's Out list conflict with a peer in the same project over the shared stand-in inventory.
   - This record leaves the tables under `docs/research/no-fake-other-modules/` untouched and changes only the study's preamble outcome and its README index entry.
   - test-cut-shuttle's record (D8 there) edits the rows of `docs/research/no-fake-other-modules/shuttle-reed.md` that name a fake it removes, and adds a Review criterion that no such row names a removed fake.
   - The dobbyengine rows sit in `mail-board.md`, which test-cut-board-creel-slack's record also reads. If every member of the project rewrites the same preamble line, each later landing merges it by hand. This record's own Open risks admits that.
   - Question for the parent: should every member of the `test-cut` project handle the inventory the same way? Either strike or annotate the rows of the fakes it deletes, as test-cut-shuttle does, or leave the tables and let one place record the outcome, so that members don't each rewrite the study's preamble.

2. MEDIUM, class `decision`: rejecting the cap test departs from the model method the entry tells the run to follow, and from two peers.
   - The entry says to read `1031baff2` and the other model commits "and follow their method". `1031baff2` added the builder-call cap test, which fabric kept.
   - This record rejects a cap (in Auto-mode assumptions and Rejected alternatives).
   - test-cut-webster (its D8) and test-cut-board-creel-slack (its D7) each add builder-call cap tests. test-cut-shuttle, like this record, does not.
   - Question for the parent: is the cap part of the method every `test-cut` member must follow, or does each member decide? The project's members currently disagree.

3. LOW: no other board contradiction found.
   - The record keeps out of `internal/beamcli`, the shed packages and the test kits, which other entries own.

**Goal points of the entry**

- Replace narrow tests with broad flows: met (D3, D5, D6).
- Follow the model commits' method: mostly met. The rule moves, rig, flows and deletions follow it. The cap from `1031baff2` is left out (finding 2).
- Map each package's rules: met at a coarse level (D1 candidate lists).
- Move rules into pure functions with table tests: met (D1, rules kept in their own package, which the entry allows).
- One shared rig per package and a few broad flows: met (D2, D3).
- Delete the narrow tests that are covered, that re-check a lower package's rule, or that pin wording or a past finding: met (D6). A critical past case is kept as a row, which matches the test-economy rule.
- Delete helpers and fixtures nothing uses: met (D8).
- No rule left untested: met (D1 criterion and D6 matching).
- The change description gives each package's test lines and tier1 git calls before and after: met (D10).
- Every gate passes: met (acceptance criteria).
- One subagent per package: covered in Notes for the plan writer.

**Entries, peers and parent commits checked**

- dobby-pass-pause-followup-ed4690 (touches battencli, not started): no conflict.
- dobby-pass-wave-followup-a0c69b (depends on this task): no conflict.
- test-cut-shed (shed packages): no conflict; the record leaves them out.
- test-cut-cli-misc (owns beamcli): no conflict; D8 avoids moving work there.
- loomcli-pair-beam-git-cut (beamcli and loomcli tests): no conflict.
- Peer records of test-cut-shuttle, test-cut-webster, test-cut-reed and test-cut-board-creel-slack: conflicts as in findings 1 and 2. test-cut-reed: none.
- Parent commits: `lym loom peers` lists none.

**Decision notes**

- No `Decision for test-cut-dobby-batten:` note exists on the board, and the record has no Added after Discussion entries.

**Tool calls**

- `lym board list` filtered for decision notes, plus `lym loom peers`: rechecked whether a note had appeared since the writer's read and which peers now have records, since my context held only the earlier state.
- Grep of the four test-cut peers' decision records for the inventory, core package, cap and these packages: my context held none of those records.
