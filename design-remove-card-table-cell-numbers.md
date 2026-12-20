# remove-card leaves stale card numbers in ranges and table cells

`remove-card-table-cell-numbers` · Task · bug, loom, parsers · draft

Depends on: [`lym-long-lived-heap-cut`](design-lym-long-lived-heap-cut.md), [`remove-card-ranged-references`](design-remove-card-ranged-references.md), [`landing-batch-ke-followup-377eee`](design-landing-batch-ke-followup-377eee.md), [`validate-plan-slot-wait-fallback`](design-validate-plan-slot-wait-fallback.md)

Imported from [issue #531](https://github.com/Knatte18/loomyard/issues/531).

**What happened.** `lym loom remove-card` rewrote only the first number of a range in plan prose, such as "cards 18 to 20", leaving the second number stale.
It also left card numbers in table cells untouched.
From the note: "Neither shows under `prose_mentions`, and `validate-plan` passes with them".

**Why it is abnormal.** The renumbered plan refers to the wrong cards, and no lym output or validation says so. The references had to be found by grep and fixed by hand.

**What to do.** Rewrite both ends of a range and the card numbers in table cells, or at least list them under `prose_mentions`.

The task `remove-card-ranged-references` covers ranges and mixed lists and lands first:
read what it built, and do only what remains, table cells included.

Provenance: test-cut-cli-misc/burler-plan-r1.md
