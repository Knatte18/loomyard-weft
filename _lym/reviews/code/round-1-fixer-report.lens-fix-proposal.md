```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals for F1 and F2 as the fixer carried them out.

No findings.

- **F1 (add `RaddleFile.Parked` to `intentionallyNil`):** I could not build a case where this is wrong. Batten wires no raddle row, so the seam stays nil there, and the entry matches the sibling `RaddleFile.*` entries. The gate's guard step passed, including `TestWire_EverySeamFilled`.
- **F2 (name a parked task only while it is a draft):** The fixer tested draft status alone, not draft status plus a zero `Released` stamp as the review proposed. I tried to break this and could not.
  - A task a filing write released holds a non-draft status. It drops out of the notice either way.
  - A task re-drafted after a release, as `loomcli/wiring.go:295` does with `SetRunStatus(slug, StatusDraft)`, is held again. Draft-only keeps naming it, which is correct. The proposed zero-`Released` test would have dropped it from the notice wrongly, so the deviation is sound.
  - A slug missing from the task list reads `false` in the draft map and is never named. That matches `Parks.Of` returning no park for an unknown slug.
  - The inner `slug` loop variable shadows the outer run `slug` inside the closure. That existed before the fix and the closure never uses the run slug, so it is harmless.

Throwaway repositories created: none.

No further tool calls were made.
