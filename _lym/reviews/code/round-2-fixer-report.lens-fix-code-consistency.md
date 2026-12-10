```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F1 fix (load-gap wording in the study outcome and its README index entry) against the text around it and every other place that states the same figures.

Unchecked list: none. I re-ran F1's search over `docs/` and `_lym/landing/summary.md` for the before and after figures. They appear in only three places: the study's outcome at `report.md:10`, the index entry at `README.md:473` and the description's table at `summary.md:49-50`. All three now name the load gap. The description already did, at `summary.md:54`. Every other hit for 19.4 or 21.5 is an unrelated figure in another study.

The new wording agrees with the description. The before runs ran beside other test runs, the after runs ran alone, and part of the fall is load. Both edits keep the figures, as the ruling asks.

no findings

Throwaway repositories created: none.

Tool calls:
- grep across `docs/` and `summary.md` for the speed figures, to rerun F1's set search. My context held only the two edited files and the review.
- grep of the study, `summary.md` and `docs/board` for other mentions of the rank 7 outcome and the load wording, to find a twin text left unchanged. My context did not show the study body or the board.
