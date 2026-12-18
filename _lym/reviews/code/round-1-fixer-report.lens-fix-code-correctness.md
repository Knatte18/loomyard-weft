```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the changed code (`GrantedHardCap`, `RecordHardCapGrant`, and the new `TestRecordHardCapGrant` row) with concrete inputs.

No findings.

- **`GrantedHardCap`, carried grant:** a grant with `Generation` 1 in a run directory whose generation record says 2, with `hardCap` 1, returns 2.
- **`GrantedHardCap`, same generation:** a grant whose generation matches the record falls through to the digest check. With round 2 and cap 1 that gives max(1,2)+1 = 3, so the cap is lifted past the granted round, as intended.
- **Old grants:** a grant with no `generation` key reads as 0, and `grant.Generation &gt; 0` is false, so the digest path applies. Run directories with no generation record behave the same way.
- **Unreadable generation record:** `GrantedHardCap` now returns an error where it didn't before, because it reads a record it didn't read earlier. The `grantedHardCap` wrapper turns that into an unraised cap plus a Warn, so no caller breaks.
- **`RecordHardCapGrant`:** the generation is read after the digest and before the file is created, so a read error leaves no partial file. A malformed generation record now gives that read error instead of `ErrHardCapGranted`, which I judge harmless.
- **Test row:** for the new row, `wantRound` is 2 and `layoutCirclingRun` now runs for rounds 1 and 2. That is needed because `ResolveRound` finds the latest round from review files, and the gate failed before that fix. For the other rows `wantRound` is 1, so their layout and assertions are unchanged.
- **Test red-check:** the carried row separates the two outcomes (fresh 3, carried 2), and the parent's red-check showed it fails with the generation branch disabled (it got 3). So it fails with the defect in place.

I made no further tool calls and created no throwaway repositories.
