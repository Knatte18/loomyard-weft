# Reply 1

Fixed `uses-later-target/1-bullet-cut-short`.
Card 1 listed `internal/raddleparser#validProposal` under Uses, and card 2 edits that fixture.
I removed the Uses line from `_lym/plan/01-bullet-cut-short.md`.
Card 1's test still names `validProposal` in its text.
It needs the fixture as it stands at base, so it does not depend on card 2's change.

`lym loom validate-plan` now returns `ok: true`.

Left alone: nothing.
The lens review record was not touched.
