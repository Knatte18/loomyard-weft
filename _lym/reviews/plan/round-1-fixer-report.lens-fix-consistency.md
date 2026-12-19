```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix's change set for agreement with its sibling cards, cross-references and twins.

**LOW: card 18, the host-run step's numbered setup list omits the batch report.**
- The changed text reads "does its own setup inside its `t.Run` … in this order", then lists items 1–5. It names `state.json`, the transcript and the second branches, but not the batch's report.
- `ResetForTent` reads that report, and `newHostResetFixture` writes it with `runplan.WriteReport` (`internal/webstercli/hostreset_test.go:86-92`).
- The same card's host-run step also plants and refuses links in what it reads. A coder following the list as complete would get "no readable report".
- The "as `newHostResetFixture` does" pointer softens this.

No other disagreement found in the changed overview lines or in cards 10, 15, 16, 19, 20, 21 and 22. Card 17 and the unchanged cards need no twin edit.

No throwaway repositories created.

Tool calls:
- One Bash call: read card 17 and grepped cards 01–09 and 11–14 for rig, stencil, ratchet and inventory references. My context lacked those files.
