```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff's changed functions and branches.

**List (function or branch, case run, result)**

`internal/runplan/begun.go`
- `doneCardIDs`
  - Nil state gives a nil map, and lookups and ranges on it are safe. Correct.
  - A nil batch entry, a non-terminal batch and a terminal `failed` batch are all skipped. Correct.
  - A legacy record without `Cards`, key 3 and slug `old`, gives `03-old`. Correct.
- `DoneCards`: for a nil state, every lookup is false, so it returns nil as before. A recorded id the plan lacks is skipped. Correct.
- `FrozenPlanFiles`
  - A nil state and empty `Batches` give nil. This is the same condition as `overviewFrameEditedFindings` (`internal/loomshed/gates.go`). Correct.
  - A batch in flight freezes the overview alone. Correct.
  - A done batch gives `<id>.md`, which matches `cardFileName`'s `%02d-%s.md`. Correct.
  - The done set is at least as wide as `EditedDoneCards`': a record without `CardHashes` is frozen though the validator cannot check it. Safe.

`internal/loomcli/renumber.go`
- `runCardVerb`
  - Failures of the lease, the position parse and `loadState` return before `FrozenPlanFiles` runs. Correct.
  - A position at or before the bound is refused first. Every done card is at or below the bound, so no frozen card file can be moved or removed, as the planparser contract requires. Correct.
- `insertCardVerb` and `removeCardVerb`: both pass `frozen` on. Correct.
- `mentionEntries`: nil input renders `[]`, not `null`. Correct.

`internal/planparser/renumber.go`
- `InsertCard` and `RemoveCard`
  - Nil `frozen` behaves as before the diff. Correct.
  - An insert at last+1 moves nothing. The frame is unchanged and no mention is held. Correct.
- `applyRenumber`, frozen card that stays: `keepFrozenLines` returns no refs, so the file is neither journaled nor written. It stays byte-identical. Correct.
- `applyRenumber`, frozen overview: lines before the Card Index heading, and from the section's end on, are restored. That is the same boundary `OverviewWithoutCardIndex` cuts. Correct with and without frontmatter, and with the Card Index as the last section.
- `applyRenumber`, failure paths: the new code runs before the journal is written. A later failed step restores the overview from the journal, and frozen cards were never touched. Correct.
- `keepFrozenLines`
  - Empty `refs` and `kept` return the text unchanged and a nil `held`. Correct.
  - A line with both a ref and a kept mention is held once. Correct.
  - Map iteration order is random, but `sortMentions` sorts by file and line with one entry per line. Deterministic.
  - Line counts match, since both rewrites work per line. Correct.
- `sortMentions`: nil is safe. Correct.
- `cardIndexSpan` and `cardIndexLines`: with frontmatter closing at line j, the shift is j+1. Same result as the old code. Correct.
- Second renumber over text an earlier call left stale: **not correct in what it reports**, see the finding.

**Finding**

1. LOW, `design`, `internal/planparser/renumber.go:350` (the same gap for frozen cards at `:315`)
   - **Summary:** from the second renumber on, `frozen_mentions` misses stale card ids and misdescribes bare references.
   - **Case:** the plan is alpha (done), beta, gamma, delta, and the frozen text holds `4-delta` and `card 4`.
     - The first insert at 3 makes delta card 5. Both references stay and are reported.
     - A second insert at 3 reads the frozen text against the current numbering, where card 4 is gamma.
     - `cardIDTokens` needs the number and slug to match (`renumber.go:499-502`), so `4-delta` matches nothing. A line holding only that id is not reported.
     - `card 4` is reported as reading "by the numbering before the call", but it means delta under the numbering before the first call.
   - **Contradicts:** `contracts/specs/loom-plan-spec.md:321-323`, the `FrozenMentions` doc (`renumber.go:89`), and both help texts (`internal/loomcli/renumber.go:290-293` and `:330-333`).
   - **Impact:** the plan files are still right and the validator still passes. Only the report and the stated reading rule are wrong.
   - **Smallest fix:** reword those texts. A frozen reference keeps the numbering it was written under, which may predate earlier calls, and `frozen_mentions` lists only the lines this call would otherwise have rewritten or reported.

No swallowed error and no inconsistent state on a failure path found. I ran no tests; the cases were traced by reading.

**Outside my lens:** the `ProseMention` type doc (`renumber.go:68`) still describes only a bare reference with no faithful rewrite, but the type now also carries frozen lines with card ids.

**Tool calls**
- One search, for Go and contract readers of `Applies to` and Shared Decisions, callers of `RestampFingerprint`, and the rest of `mentionedCardSpans`. My context did not show whether any code parses card numbers out of frozen overview text, or whether Weaver records the frame. No code parses them, and Weaver does record the frame through `RestampFingerprint`.
