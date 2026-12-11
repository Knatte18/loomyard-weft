```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals behind F1, F4 and F5 (fix-proposal lens).

1. **MEDIUM** — `internal/loomshed/raddlefile.go` `finish`, `if !current.PartsReleased` (F4).
   - **Summary:** the mark is not tied to a proposal hash, so a second filing in the same run would never release its beam parts.
   - **Case:** a beam filing releases, then halts at notify or end_entry. The operator runs `lym loom goto --to Raddle-Write` instead of resume. A new proposal with fresh slugs files, `finish` sees `PartsReleased` true, and the run ends Done with the new parts draft. F1 then keeps them out of every offer.
   - **Evidence:** the only writes to the state I saw are `sendBack`, which clears `Approval` and not this key, and the `EntryPosition` reset at `raddlewrite.go:107`. The old code released on every pass. `NoticeSent` has the same shape already.
   - **Unverified:** that a second filing passes every check after a landed one. I saw only that store-held slugs count as taken (`raddleparser/check.go:636`).

2. **LOW** — `internal/autonomyengine/release.go` `raddleFiled`, the `offerDrafts` doc, and `_lym/landing/summary.md` (F1).
   - **Summary:** a renamed filed draft escapes the guard and is offered.
   - **Evidence:** only `writeRaddleStore` writes `store.json` (`raddlefile.go:161`, `:319`), and `Board.Rename` (`rename.go:38`) does not call it. The `Filed` list keeps the old slug, so `Holds(newSlug)` finds nothing. This contradicts "A draft task a raddle run filed is never offered".

3. **LOW** — the `offerDrafts` doc, "is never offered, since its filing releases it" (F1).
   - **Summary:** both halves overstate.
   - **Reason clause:** the filing does not release a beam's parts (step 4 does) or a parked part.
   - **"Never":** `store.json` is written after `board.json` is saved (`raddlefile.go` `FileRaddle`, the after-save callback). If that write fails on a beam filing, the draft parts are unlisted and can be offered until the row is re-stepped.

4. **LOW** — `internal/autonomyengine/release.go` `qualifies` and `doc.go` (F1).
   - **Summary:** one raddle-filed draft in a non-beam, non-done project also hides every hand-written draft sibling, for as long as it stays draft.
   - **Case:** a filed part is parked, the park is lifted, and it stays draft. A task added to that project by hand is never offered, because `allQualify` is false.
   - **Context:** the review asked only that a project whose draft members are all raddle-filed be withheld. Withholding the mixed project is defensible, since releasing the project would release the filed draft, but no changed text says the siblings are withheld.

F5: no findings.

Tool calls:
- `grep` for raddle handling in `rename.go`, `slugrule.go`, `store.go` and `raddleparser`: my context did not show whether rename touches the store, or the store-held slug check.
- `grep` for `store.json` writers and `sed` of `slugrule.go`: needed to confirm that no rename path rewrites the store.

No throwaway repositories created.
