```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review proposals the fixer carried out (F1–F7).

**BLOCKING**: `internal/reportengine/digest.go`, the `entrySlug` closure's handle fallback (`if current := slugOfHandle[handle]; current != "" { return current }`), which is F3's proposal, widened by the fixer's `handleOfSlug`.
- **Summary:** board handles are reused, so a removed entry's events are filed under whichever unrelated entry now holds its old handle.
- **Evidence:** `internal/boardengine/handles.go:95-99` says `assignHandles` gives an entry "the lowest number of its letter not in use", "and a removed entry's number is given out again".
- **Concrete case:**
  - Entry `alpha` (T1) lands or posts and is then removed, and a new entry `newthing` is created and gets T1.
  - The span's `alpha` events carry `{T1, alpha}`. `alpha` is not in `bySlug` and `slugOfHandle["T1"] = "newthing"`, so its landing, halt, choices and board writes show under `newthing`.
  - Through `handleOfSlug`, slug-only posts do too. An old `[operator] held alpha:` becomes a wait on the open `newthing`, which is a false "Waits for the operator".
  - Before the fix these formed an `alpha` group and counted as not open, which was right.
- The new comments in `digest.go` and `doc.go` assume a handle identifies one entry. The fixture covers only the rename case (`alpha-old`), never a reused handle.
- **Possible change:** a handle match alone cannot tell a rename from a reuse. Follow the old slug to the new one only on rename evidence, such as the `renamed X to Y` board write (`internal/boardengine/events.go:141`). Another option is to refuse the fallback when the record shows the old slug's entry was removed. Parsing the event text is the weak point of the first, and I did not check what a removal event records for the second.

I built no breaking case for F1, F2, F4, F5, F6 or F7 as proposed. F4's first-non-empty handle can only name one of several handles when a slug was reused off the board, which I don't count as a finding.

Tool calls (3 of 6), no throwaway repository created:
1. Grep for import restrictions on `slackengine`/`reportengine` and for the operator post forms in contracts; my context lacked other enforcement tests and the contract text.
2. Grep for handle functions and reuse wording in `internal/boardengine`; my context did not say how handles are allocated.
3. Read `internal/boardengine/handles.go:1-150`; needed `assignHandles` to confirm that handles are reused.
