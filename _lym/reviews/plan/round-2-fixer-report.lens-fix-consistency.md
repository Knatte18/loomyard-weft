```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the round-2 changes agree with the sibling cards, decisions and cross-references they touch, and find any twin left unchanged.

- **LOW** — Card 9, `TestSocket` paragraph: "its socket in a directory from `lymtemp.MkdirTemp`". The test now relies on `lymtemp.MkdirTemp`, but card 9's **Uses** list does not name it. That list names the test helpers the card relies on (`connectFarm`, `startListener`, `listenerOptions`), so this new dependency is a twin left unlisted.
- **LOW** — Card 12, `TestFarmRunMatchesLocal` row: "copies the real non-test sources of `internal/buildvcs` into it, with a `cmd/lym` that prints `buildvcs.Running()`'s revision and modified flag". The row now depends on `internal/buildvcs#Running`, and on card 3's stamp, staying standard-library only. Card 12's **Uses** names neither, although card 3's new sentence ("which that test's fixture relies on") points at the dependency from the other side.

I checked these twins and found them consistent:
- Memory-field removal across cards 1, 4, 6 and 11, against card 12's `farmRoute` and the new `--copies` row.
- The tree-failure cancel in card 8, card 9's `FarmLease.Run` and card 12's lease release.
- Card 7's pre-runner cancel and the cancel and kill paragraphs that follow it.
- Card 7's 100 ms pipe wait against the new `WaitDelay`.
- Card 5's pid-file ordering against its test paragraph.
- Card 9's drain bound against card 12's wording, "bounds as its drain bound states".
- The `go` lookup's refusal against card 6's statement that a run whose input closed writes no result.
- Card 3's end-to-end claim against card 12's row.

No further tool calls were made.
