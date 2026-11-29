Card 4 (board-server-routes): the card gate passed while the fabric-vocabulary guard failed in the batch gate.

The package doc said "Host header", which the fabric-sense `host` phrase ban in `TestEnforcement_FabricVocabulary` rejects, and only `--gate batch` runs that guard, so the card gate could not show it. Cost one fix round. Also, the card's "answers the stale refusal from that view" needed a refusal built from the view, since `boardengine`'s `StaleEntryError` cannot be built outside the package; the wording is repeated in `write.go`.
