# A card gate tests a package the card deletes and fails on directory not found

`card-gate-deleted-package` · Task · bug, webster, gate · running · Code-Burler-Review

## Seen

hub-view-board-cost's card 6 deletes `internal/boardserve` (2026-12-15).
Its card verify still names `./internal/boardserve` as a tier 0 package and fails with directory not found,
so the weaver reports NEEDS_PARENT although every other tier, vet and guard pass; no source change can clear it.

## Idea

When webster builds a card's gate package list from the card's files, leave out a package whose directory the card removed.