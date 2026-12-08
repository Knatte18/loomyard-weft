```yaml
lens: fix-consistency
outcome: reported
```

Task: check through the fix-consistency lens that the fixer's change set agrees with the text and code around it.

**[LOW] `dispatch`'s doc still makes the claim F5 corrected in `send`'s doc**
- **Changed text:** `internal/autonomyengine/module.go`, `send`'s doc now reads: "A forward carries the item's run, or its slug when the item's tags name none; an item about no entry, such as an offer of several drafts, carries neither."
- **The twin left unchanged:** `dispatch`'s doc at `internal/autonomyengine/module.go:131` still says "Every forward carries the item's run, or its slug when the item's tags name none, so a run's teardown can drop it."
- **Why it's wrong:** `dispatch` passes every handed item to `send`. A handed item can have an empty slug, since `internal/autonomyengine/item.go:46` says "Slug is the run the item concerns, empty for a line about no run". Such an item with no tags is forwarded with an empty `Run` tag, just as the batched offer is. So the "Every forward" claim is false in `dispatch`'s doc as well.

No other disagreements:
- The stencil's lines 17–19 are consistent with the new F1 wording.
- `doc.go:61-65` and `docs/overview.md:2342-2350` describe the wait and the batching in terms the F6 and F7 changes still satisfy.
- The F8 docs match the stencil's one-line-per-draft format.

I created no throwaway repository.

Tool calls:
1. Grepped `doc.go`, `docs/overview.md`, the orch role files and the package sources for draft-offer and quiet-window text. My context didn't have the sibling docs that describe the offer.
2. Read the matching spans of `doc.go`, `docs/overview.md` and `relay.go` to check those siblings against the changed behaviour. My context only had the grep hits, not the full spans.
