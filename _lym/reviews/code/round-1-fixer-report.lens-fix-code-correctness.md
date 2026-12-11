```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (`settle`, `changeEntry`, `removeEntry`, `dropReferences`, the new rows).

no findings

Traced from context:
- **`settle`:** it terminates, because the waiting set shrinks on every repeated pass. Lost or absent entries count as settled. A refused step's losses are recorded once, on its last run.
- **Removals:**
  - A project listed before its member lands on the second pass.
  - A member whose removal is lost leaves the project refused with "open members".
  - A member removed while its project is refused is still stripped from the project's `order`.
- **`dropReferences` on the judging clone:** the store is not mutated through it. The existing `RemovalLeavesNoOrderOrAheadOfNamingTheRemovedEntry` row would show a leftover `""` in `order` if it were, and the gate passed.
- **Kind change:** the project rule fires only when origin's entry actually leaves the project kind. Deferred changes read their index at call time.
- **Signature changes:** `changeEntry` and `removeEntry` are called only from the `Apply` loop shown, and both call forms handle the new returns.
- **New rows:** each was seen failing with its covering code broken.

No further tool calls made, and no throwaway repository created.
