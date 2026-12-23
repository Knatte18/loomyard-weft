---
round: 1
focus:
  - "internal/rewritecli/cli.go check: a peak is stored only for a block with no failing reason, while the record says the peak of a finished block is stored. Settle whether that departs from the record, whether it is stated as a departure, and what a later failing check of the same block leaves stored."
  - "internal/rewriteengine/check.go with rate.go StorePeak: when a block has more than one worker transcript (a failed block run again), or is checked after the round was divided again, settle which worker's peak is stored, under which model, effort and file bytes, and whether the measurement is replaced or duplicated."
  - "rate.go MeasuredRate and Block.Bytes: settle whether the highest rate with a 2*StartTokens cutoff gives the record's 'lean to the high side' and small-block rule. Include measurements that pile up across plans and never age out, plans written before the bytes field, and bytes measured on files already rewritten."
  - "cli.go divide: --rate now defaults to 0 as the 'measured' sentinel. Check the validation, the flag and Long help, and the printed rate and rate_from for each source (flag, measured, default) against what they claim."
  - "contracts/stencils/engine/{claude,codex}/edit-directive.md: the background exception reaches every role that gets the directive. Settle whether another stencil, spec or guard contradicts it or becomes looser through it, and whether the coordinator's session receives this directive at all, since rewrite-coordinator-spec.md step 3 points to it."
  - "contracts/specs/rewrite-coordinator-spec.md against the parent's four lead decisions and the pilot wording: can each step be carried out as written? Look at the skills named in the lead prompt, the missing-skill restart, the single first lead whose area never fully passes, and a pilot block near the full target."
  - "rewrite_integration_test.go and rate_test.go: settle whether they exercise storing through check (failing block, zero peak, re-check replacing) and the stored measurements surviving a divide, and whether any claim in the test comments does not match the figures."
---

Seeded from the decision record and the diff of the two commits. No finding has been judged.
