# PATTERN.md sits at its headroom line, so every new entry stalls a run

`pattern-md-at-headroom` · Task · enhancement, pattern, lint · draft

Depends on: [`peer-service-pairing`](design-peer-service-pairing.md), [`autonomy-board-module`](design-autonomy-board-module.md), [`loomcli-core-records-await`](design-loomcli-core-records-await.md)

## Seen

PATTERN.md stood at 15,522 bytes on 2026-12-18, 42 bytes under the headroom line of `internal/patternlint` (15,564, 95% of 16 KiB).
That day, two runs each had a new entry declared in their decision record, `peer-service-pairing` (PATTERN-peer-join) and `loomcli-core-records-await` (PATTERN-loom-core).
Each failed the headroom lint and stopped to ask the orch which other entries to shorten.
The orch had to split the entries between the two runs so that they would not conflict in PATTERN.md.

## Idea

Give PATTERN.md room on its own: one task shortens every long entry's wording and moves the detail to its background file, leaving the rules unchanged.
Its target is a margin under the line, such as 2 KiB.
A Discussion that declares a new PATTERN entry then also states which entries it shortens, when the entry would pass the line.
