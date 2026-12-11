```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the set searches behind F1, F3, F5, F6 and F7 and check that the fixes cover every member of each set.

**MEDIUM — F1, card 4 (`_lym/plan/04-decide-takes-a-reading.md`).** Card 4 edits `internal/loomcli#loomCLI.wire` and has no `cmd/lym#fileLengthRatchet` target or file-length sentence.
- `loomCLI.wire` is at `internal/loomcli/wiring.go:621`, and `fileLengthRatchet` lists that file at 1663, its exact current count.
- Card 4 moves `loomCLI.wire` to the new `Decide` signature, passing `stopclass.Reading{...}`, so the call can grow or wrap by a line.
- Cards 3 and 7 now carry the ratchet fix for the same file. Card 4 is the same kind of card and was missed, so the set is not covered.
- The fix is to add `cmd/lym#fileLengthRatchet` to card 4's **Edit** and give its Intent the same sentence about `internal/loomcli/wiring.go`.

**No findings on the other set searches:**
- **F1, other ratchet files:** I found no further ratchet file named in a card's Edit list.
  - `internal/battencli/drive.go` (`driverDepsFor`) is not in the ratchet.
  - `internal/beamcli/dobbyautonomy.go` (`dobbyAutonomy`, `heldRoundReading`) is not in the ratchet.
  - `internal/sheddriver` symbols that card 4 and 7 edit sit in `stopidentity.go`, `landingrerun.go` and `arbitrate.go`, none ratchet-listed. Only `drive.go` (`Deps`, line 107) is, and card 7 covers it.
- **F6:** `grep "names the levels"` on `docs/overview.md` finds only lines 2452 and 2517, and both are now named in card 15.
- **F7:** `contracts/orchrole/role-beams.md` names levels only at lines 11 and 90.
  - Line 11 is `project-or-wide` and line 90 is `cancel`; both are in card 14.
  - Line 62 is about the `trail` and `off` landing modes, which are not levels, and card 14 already says they stay.
- **F5:** `internal/loomcli/doc.go` is now under **Edit** in card 8 and under **Uses** only in card 10, which comes after card 8. `internal/sheddriver/doc.go` is under **Edit** in card 8 only. Cards 3, 4 and 7 no longer list either file under Uses.
- **F3:** card 8's **After** already includes 7, and cards 12 and 13 now name the cards they need.

Tool calls (2 used):
1. One batched shell call read the ratchet list, the overview "names the levels" lines, `role-beams.md`'s level names, and the plan's `doc.go` and ratchet references. My context had none of these.
2. One batched shell call located `driverDepsFor`, `intentionallyNil` and the card 4 wiring references. My context lacked where those symbols live.

Throwaway repositories created: none.
