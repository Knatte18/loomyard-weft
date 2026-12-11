```yaml
lens: fix-code-consistency
outcome: reported
```

no findings

The only places that state the 64/67 split are `run-time-savings-study.md:11` and `README.md:524`. Both now name the 67 as continues of every kind, with 64 decision-class and, in the README entry, 3 budget continues. The study's own text also gives the 3, on the line after the one I searched. The change description (`_lym/landing/summary.md:14`) agrees. The other `64 of` hits concern unrelated studies.

The README sentence now reads slightly awkwardly: "…before it escalates, of 67 round-1 continues of every kind, 64 answered…". That is a style point, not a mismatch.

Tool calls:
1. `grep` for the "67 round-1", "64 of" and "round-1 continues" phrasings across `docs` and the change description. It checked whether any sibling states the same counts, which my context lacked.

No throwaway repositories created.
