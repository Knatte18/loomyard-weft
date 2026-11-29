Lens: fix-consistency. I checked whether the changed plan text agrees with its sibling cards, the shared decisions and the code it points at.

Findings:

1. MEDIUM. Card 4, the "Callers" bullet: "Each caller wraps a parse error as `parse <at>: <error>`, so a record that does not parse prints today's text, `parse <path> at <tip> in <root>`, unwrapped by anything else (D5)."
   The words "unwrapped by anything else" disagree with the callers the bullet describes. Today both pairteardown callers put the reader's error inside their own outer message. So the parse text only stays unchanged if each caller keeps that outer message around the new `parse <at>: …`.
   Evidence:
   - `internal/pairteardown/handover.go:239-241`: `fmt.Errorf("pairteardown: hand over the run %q: read its batten record on origin: %w", slug, err)`
   - `internal/pairteardown/handover.go:308-310`: the same pattern in `HandOverOwnedElsewhere`.

2. LOW. Card 5, "The verb's flow": "The verdict wraps a failed archive as today: `ErrArchiveFailed`, the pair's slug, then the runner's error."
   Card 5 creates no verdict for the outer flow. Its only verdict symbols are `TakeoverLandStop` and `TakeoverLandVerdict`, which judge one branch's landing. Cards 6 and 8 each create a verb-level verdict (`HandOverVerdict`, `DiscardVerdict`). So "the verdict" here names a step that has no symbol, unlike its two siblings.
   Evidence: card 5's Create list against cards 6 and 8's Create lists.

3. LOW. Card 5, "One branch's landing": "`TakeoverLandRule` reads `Snapshot.Land TakeoverLandFacts`".
   For `TakeOver`, the card says "`Snapshot` gains `TakeOver TakeOverRunFacts`". It never says `Snapshot` gains a `Land` field, yet the rule reads one. Cards 6 and 8 state each `Snapshot` addition explicitly.
   Evidence: card 5's two Intent paragraphs.

4. LOW. Card 4's ImpactSummary still says only "Three exported reads and two exported types change their shed types to fabric's own". After the F14 ruling, two of those reads also gain the `at` return value, and the summary does not mention it.
   Evidence: the card 4 Edit signatures `(status []byte, at string, found bool, err error)`.

Tool calls:
- I read `internal/pairteardown/handover.go:236-246` and `305-314`, and grepped the `adoptcli` callers of `OriginRun`. My context did not show how the callers wrap the reader's error, which finding 1 depends on.
