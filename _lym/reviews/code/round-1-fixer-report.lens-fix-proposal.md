```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out for F1, F2 and F4. I used no further tool calls.

**LOW — `_lym/landing/summary.md`, "Merged batch flows" bullet**
- **Summary:** F2's restoration makes this bullet incomplete. It still says the three-run subtest asserts that "the leader and a member each record, land and keep in their index row their own chain commit".
- **Evidence:** The subtest now also asserts the tip member `three` (`last`, `lastSeen`, `requireRow("three", ...)`). The "Behaviours no longer reached" bullet about the tip member was dropped, so the description no longer mentions the tip member's assertions anywhere.
- **Scope:** A reader would notice this. It does not make the description wrong.

I could not break the F1, F2 and F4 proposals:
- **F1:** The registrations are built at package initialisation, so each key keeps a stable pointer. A start state missing from `runsHubStartStates` fails the test with a clear message. `append([]string{"one","three"}, leftOutMemberSlugs...)` in the list's initialiser is covered by Go's dependency ordering of package-level variables. The leave-out test takes `slices.Clone(leftOutMemberSlugs)` before it appends `elsewhere` and `blocked`, so it does not mutate the shared slice.
- **F2:** The tier 1 run of the batch tests passed. The proposed `third := q.rev("HEAD")` agrees with the old `"HEAD"` ref in the landings map. Whether the new tip-member assertions fail when the tip member's recorded commit or index row is wrong is unverified, as the review itself says. That needs a red-check.
- **F4:** The proposed wording is accurate. Only the single-cause leave-out bullet remains under "Behaviours no longer reached".

No throwaway repositories created.

Tool calls: none.
