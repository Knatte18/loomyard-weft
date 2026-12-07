```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal check of the proposals the fixer carried out (F1, F2).

no findings

- **F1:** the records read in context bear out the counts. `gate_key` ties the three 76/76 runs to darn-write, code-burler-fix and finalize, so the table does not rest on the time-order match the review left unverified. The 64/64 run is the only one with `scope_form: targets`. None of the four had a failed or skipped test.
- **F2:** the gate records stamp times at +01:00, and provisioning at 16:52 precedes the first run at 16:56:46, so the stated zone fits.

Further tool calls: none. No throwaway repository was created.
