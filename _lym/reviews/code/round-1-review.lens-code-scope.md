```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the goal's points, and each goal point to the changes that build it.

**Goal points** (decision record alone; no `Added after Discussion` entries, no rulings)
- G1: check the listed claims and correct the doc where it is wrong
- G2: use few words; cut lists that go stale, or point to where to look them up
- G3: skip claims that are wrong, already corrected or too small
- G4: docs only; a `pattern` rule keeps its force and reach; where the code breaks a rule, leave both and name it
- G5: correct design docs only where they say how the code is today
- G6: delete `docs/logging-inventory.md`, its link and its test row
- G7: no report; the change description gives the count and names the broken rules

**Changes → goal point**

| Change | Traces to |
|---|---|
| README (4 claims) | G1; the scoper list is cut under G2 |
| `code-comment-conventions`, `dotnet-hub`, `gate-farm`, `getting-started`, `hub-view`, `languages`, `python-hub`, `rust-hub`, `skills`, `slack-app`, `typescript-hub` | G1, G2 |
| `reed-exploration` (header note, dropped "(current)"), `reed-proposal` | G1, G5 |
| `overview.md`: module-import sentence, `Land` notice | G1 |
| `overview.md`: inventory link; `docs/logging-inventory.md`; `vocabScanAllowlist` row | G6 |
| `claude-accounts`, `claude-trust-dialog-repro`, `tmux_scripting`, `weaving-glossary` | G1, G2 |
| `weaving-glossary`: the `weaver` row now points to "Agent nouns" | G1 (claim :186) |
| `shared-libs/*` | G1, G2 |
| `pattern/*` descriptions of the code | G1, G4 |
| `pattern/*` lists replaced by pointers (gate-farm, refusal, shed-driver, shuttle, test-isolation) | G2 |
| config-layers: strict and degrading caller sets cut | G1, G2, see finding 2 |
| pair-remote: "So every teardown route releases the claim." cut | forced by the claim :191 edit |
| single-repo-hub: `Rule:` line now names `PushCloneBoard` | G1 (claim :58); same obligation, other function named |

No change is untraced.

**Goal points → changes**
- G1: built by the changes above. The claims with no edit are:
  - the 18 for `docs/design/gui/spec.md`, see finding 1
  - the rule breaks the change description names
  - bolt-squash:11 and hub-events:20, which the description accounts for
- G2: built, bar the missing pointer in finding 2.
- G3: used for the claims left alone.
- G4: built. The only non-doc change is the row G6 asks for. The wrong recipe and testdata comments are correctly left and named.
- G5: built for the reed docs, not fully for the gui spec, see finding 1.
- G6: built in full; outside `docs/research` records, no reference remains.
- G7: built.

**Findings**

1. **LOW, `scope`**, `docs/design/gui/spec.md:197`
   - **Summary:** the one passage of the spec that says how the code is today was left incomplete.
   - **Detail:** the Board section has a list headed "Where the built view differs from the sketch:", with two entries. The goal puts such text in scope. The description skips all 18 spec claims because the spec "states a design and not what is built", which is not true of this list. The Board claims (:166, :171, :182, :192, :195) are differences of the kind it lists.
   - **Evidence:** the spec says that on a queue move "the section redraws from the board's answer", but `internal/hubview/templates/board.html:5` targets `closest .panel`, so the whole panel redraws. The list does not say so. I checked only this one of the five in code.
   - **Fix:** cut the list or point it to `docs/hub-view.md`, which describes the built view. Otherwise add the missing Board differences. The other spec claims are rightly skipped.

2. **LOW, `scope`**, `pattern/PATTERN-config-layers.md`, `### Strictness`
   - **Summary:** the strict and degrading caller sets were cut with no pointer to where they now stand.
   - **Detail:** the text still says "a caller adopts exactly one", but no longer says which callers are held to which policy. Nothing under `pattern/` or in `PATTERN.md` names the test that pins the sets. The goal allows cutting a stale list, but here the sets are a pinned part of the rule's reach. The other pinned lists in this diff got a pointer.
   - **Evidence:** `cmd/lym/configstrictness_test.go` pins both sets in `configStrictnessDegradingSet` and `configStrictnessStrictSet`, and its comments send the reader to this background for the membership rule.
   - **Fix:** add one line saying `cmd/lym/configstrictness_test.go` pins which packages call which.

**Tool calls** (no throwaway repository created)
1. The rest of `docs/design/gui/spec.md`, with a grep for "built", "today" and "differs": my context stopped at line 215.
2. `PATTERN-tolerant-records.md`, with greps for `configstrictness` and `lymnet/internal/records`: not in my context, and needed to judge the rule's reach and the missing pointer.
3. A grep of `internal/hubview/templates/board.html`: my context held only its `Copy slug` lines.
