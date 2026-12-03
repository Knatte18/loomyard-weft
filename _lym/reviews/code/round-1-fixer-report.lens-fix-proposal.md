```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer's proposals for F1, F2 and F3 as the fixer carried them out.

no findings

What I tried against each proposal:

- **F1:** A window admitted early can reach its limit before the reset: from 50 % used, five sessions at 8 points an hour reach 100 % in 1h15m, with 4h to the reset. Running sessions then hit the behaviour in the `## At a usage limit` section, and the `#at-a-usage-limit` anchor matches that heading.
- **F2:** (95 − 82) / 4 = 3.25, with the 5h horizon capped at the 4h reset, and (95 − 58) / 1 = 37. The ratio is about 11.4. `weeklySpendScore` reads no horizon, and `orderCandidates` still sorts an admitting account ahead of a refusing one.
- **F3:** The non-test forecast readers shown in the parent's search are the five-hour admission and score paths and the account display paths. No seven-day forecast enters the order, and the week's refusal reads `used` through `weekSpent`.

Tool calls: none; the inherited context held what this lens needed. I created no throwaway repository.
