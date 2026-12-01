# gatecli tier1 tests exceed the 4 GB memory cap

`gatecli-tier1-memory-cap` · Note · bug, gate

## Seen (2026-12-01)

In `fabric-core-records-guards`, one local `lym gate test --tier 1 --all` run had `gatecli.test` killed by the memory guard at 4980 MB, over its 4096 MB cap.
Not investigated.

## Idea

Find what in `internal/gatecli`'s tier1 tests holds that much memory (farm rigs, built binaries, parallel subtests), and cut it or split the package, so a full tier1 run stays under the cap.
