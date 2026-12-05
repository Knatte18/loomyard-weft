```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals for F1 to F5 as the fixer applied them.

1. **LOW** — `_lym/landing/summary.md`, Design decisions, third bullet: it still says the report "links `docs/benchmarks/gate-test-xdr.md` for OSL-1046's figures".
   - F3 corrected the report to say that file holds OSL-1046's gate test timings, and that the 3 ms per start is a separate probe figure.
   - The summary was not updated to match, so it repeats the claim F3 removed.

2. **LOW** — `docs/research/platform/landlock-cost-2026-12.md`, finding 3 heading: "The git workload shows no cost beyond the load's spread" sits above a body that says the first two restricted runs exceed the slowest plain run on four of five git steps.
   - The figures are now right, but the heading still reads as a no-cost verdict, which the body qualifies.
   - The reviewer's proposal was to keep the claim only for the third run, and the heading applies it to the whole workload.

3. **LOW** — `_lym/landing/summary.md`, Findings on Neve: it has no bullet for the new-binary first-run separation (8.3, 8.4 and 2.2 ms restricted against 1.1, 1.8 and 1.3 ms plain).
   - The review's F1 fix said to check that the summary's Findings on Neve still agree after the rewrite.
   - The bullet "No fixed per-start cost shows" and the "below about 1 ms cannot be told from noise" bullet do not contradict the report, but the summary omits the one measurement where the report says the modes separate.

F2, F4 and F5 hold. The F2 figures reproduce from the table: `stat` rose 0.1 to 0.4 µs, a mkdir and rmdir pair rose 0.8 to 12.4 µs, and 3000 × 0.4 µs is 1.2 ms. The F4 doc text matches the review's grounding. The F5 text matches the review's diff reading.

Tool calls made: none. Throwaway repositories created: none.
