```yaml
lens: fix-way-forward
outcome: reported
```

Task: check the ways forward this round's fix added to `decision-record.md` (D1, D3, D9, D12 and the tier0 and tier1 criteria), through the fix-way-forward lens.

Ways forward the fix introduced:
1. D1: "a rename whose letter the committed list still lacks … waits for a later walk, and the legacy value keeps loading". This is reachable. Every walk recomputes the missing letters in its hub-wide step, so the first walk whose hub-wide step runs adds the letter and the rename follows. Meanwhile the legacy value loads under D1's reading.
2. D3: "While the hub sets no list, no letter is refused as unlisted … once the hub sets the list, the rules below apply". This leads to finding 1 below.
3. tier0 row "with no list set and numbers 1 and 2 registered, `auto` takes its candidates from `A` and `B`". A tier0 test can build this from a registry fixture with no list set.
4. tier1 row: the list commit lands before a worktree's beam.yaml rename, and the rename is held on a walk whose hub-wide step is skipped. This is reachable: the hub-wide step is skipped when the board cannot be brought up to date (walk.go's `walkHub` doc), so a tier1 walk can build that state.

Findings:

- LOW. Concerns D3's new sentence "once the hub sets the list, the rules below apply as written", read together with D1's walk on a hub with no list set. Moving from no list to a set list has no stated way forward for the letters already in use. On a hub with no list, the walk writes letters such as `B` into entries and beam.yaml and adds nothing to any list, because the update step applies only "When the hub sets claude.account_letters". The fix does not say what the command that sets or adds a letter writes when no list is set. If it writes only the named letter, a hub that was using `A` and `B` and runs it with `C` gets the list `[C]`. Every value already lettered `A` or `B` is then refused under D3's line "A letter written as a letter that the hub's list lacks is refused". That refusal names the command, so the operator can recover by adding each letter in turn. The gap is that the first set seeds nothing from the letters in use. Evidence: in D1, the list is updated only "When the hub sets claude.account_letters"; in D3, the list "is unset by default", and the refusal names "the command that adds it".

No further tool calls were made, and no throwaway repository was created.
