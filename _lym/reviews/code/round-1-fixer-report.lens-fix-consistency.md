```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix set (report findings 1 to 3, `summary.md`, `main.go` doc) for sibling and twin disagreements.

**MEDIUM — `_lym/landing/summary.md:40` (Design decisions) still credits `gate-test-xdr.md` with OSL-1046's per-start figures.**
- It reads "links `docs/benchmarks/gate-test-xdr.md` for OSL-1046's figures".
- Fix F3 changed the report (`landlock-cost-2026-12.md:17`) to say that file holds that machine's gate test timings, and that the 3 ms comes from OSL-1046's `machinecost probe` figure.
- The summary's twin line was left as it was, so the two now disagree on what the link holds.

**LOW — the summary's "Findings on Neve" omits the new-binary result that report finding 3 now states.**
- The report says the new binary's first run separates: restricted 8.3, 8.4 and 2.2 ms against plain 1.1, 1.8 and 1.3 ms.
- The summary's second and third bullets read "No fixed per-start cost shows" and "a per-start cost below about 1 ms cannot be told from noise", and say nothing of it.
- The review's fix asked that finding 4 and the summary's Findings on Neve still agree after the rewrite.
- A summary reader still concludes that nothing separates on start-side measurements.

**LOW — report finding 2's reasoning and finding 3's new-binary claim are not reconciled.**
- Finding 2 (line 93 to 94) says the spread of the first two restricted runs is the machine's load, not the restriction.
- Finding 3 now says the third restricted run, the quiet one, still read 2.2 ms against 1.1 to 1.8 ms plain on the new-binary first run.
- Neither finding says whether that run's separation is a restriction cost or noise. Finding 4's "below about 1 ms cannot be told from noise" also sits beside a 0.4 ms to 7 ms gap that finding 3 calls separation.
- The reader gets no verdict on the new-binary row.

Checked and consistent:
- The `main.go` doc edit agrees with its neighbouring lines 42 to 45.
- Finding 1 and the summary's first bullet now carry the same rises (0.1 to 0.4 µs per `stat`, 1 to 12 µs per mkdir and rmdir pair).
- The `summary.md` F5 sentence matches the review's wording.

Tool calls: none; my context held every changed file.
Throwaway repositories created: none.
