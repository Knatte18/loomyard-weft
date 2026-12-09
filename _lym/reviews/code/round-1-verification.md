---
round: 1
entries:
  - key: fork-one-hour-writes-priced-as-five-minute
    status: closed
    finding: F1
    reason: "Commit 006db75be prices fork-miss and re-write excess through price_parts at the message's own lifetime split, prints one-hour cache-write tokens in Totals, and updates report.md; a fresh spend.py run gives $562.78 for fork misses, matching report.md and ranking change 4 above the darn writer move."
---
