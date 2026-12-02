---
round: 2
exclude_lenses: []
focus:
  - "Outsider-text trust in the intake decision (D5): check that the `outsider_text` mark is judged from the same read that fetched the content a note carries, and that a strand whose listing held an outsider-authored issue cannot write a note unmarked by naming a different issue."
  - "Config and replay event writers (D9 and D8): check that each event writer sits at a site that may import `hubevents` without fabric importing above itself, and that `configengine` does not import it."
  - "Board lock hold (D5, D8): check that no GitHub read runs while the board's write lock is held, and that every caller of an event append that does not hold the lock takes it with a bounded wait."
  - "Event file commit state (D8): check that a pulled board write never meets an uncommitted event line in the event file."
  - "Dobby triage held set and orch release (D6, D7): check that notes filed while the prime's `beam.autonomy` was below full are held when full returns, and that the orch acts on a `[dobby triage]` line only from the dobby's own sender."
---

Round 1 left BLOCKING design findings in the areas above, so the next round re-reads them against the revised record.
No lens is excluded: every lens that ran produced a design finding at MEDIUM or worse, bar `existing-paths` and `walkthrough`,
whose areas (event file commit state, intake record strand name) stay in focus.
