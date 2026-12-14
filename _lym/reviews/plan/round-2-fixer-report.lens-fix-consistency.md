```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix change set for agreement with its sibling cards, decisions and cross-references (fix-consistency).

1. **LOW**: card 4, `takeReleasePush`, and its test row.
   - The new rule says a push of the running serial whose `LymSHA256` is the build id refuses no run and closes the connection.
   - The untouched row under **Tests** still says "a push whose serial is not above the running one" is refused runs with its cause.
   - A row that re-pushes the running release meets "not above" and would now see a close instead. The row needs "below the running one", or a different `lym`.

2. **LOW**: `00-overview.md`, "The push's frame order".
   - It still says "A push of the release whose `lym` the farm already runs (D5's migration) sends no `lym` chunks, and the farm stores it at its checked last plugin chunk."
   - Card 4 now has one such push that stores nothing: the release the farm already runs, which closes the connection.

3. **LOW**: card 8, the `docs/gate-farm.md` bullet, the twin of F21.
   - It still says the farm "swaps its server only to a release verified against its pin and newer than the one it runs, by update or by start."
   - The list the fix added to the PATTERN background names a farm holding no release, which takes the hub's build neither verified nor newer, and a farm of an older build, which does not verify.
   - The docs sentence names neither exception. The pairing bullet covers only the fetch while no release is held.

No tool calls made beyond the inherited context, and no throwaway repository created.
