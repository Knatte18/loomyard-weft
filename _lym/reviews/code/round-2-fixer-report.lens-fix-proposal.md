```yaml
lens: fix-proposal
outcome: reported
```

**Report: fix-proposal lens on F1 (load-gap text in the study's outcome and its index entry)**

The study now agrees with the change description (`_lym/landing/summary.md:54`). It also agrees with its own measuring advice (`report.md:521-523`), which says a pair run beside other test runs is inflated. Nothing else in the study states the before and after figures, so no other passage contradicts the new text.

One finding:

- **LOW**: the added clause in `docs/research/README.md:473`, "taking `cmd/lym`'s package time from about 20 s to 8 to 9 s, part of it load, since the before runs ran beside other test runs and the after runs alone".
  - **Problem:** it's unclear what "part of it" refers to. The sentence names a package time and two figures, but never names the fall itself. So a reader can take "part of it load" to mean part of the 8 to 9 s is load. The ruling means that part of the *fall* is load.
  - **Evidence:** the study's own line, `report.md:11`, says "so part of the fall is load" and is unambiguous. The index line it summarizes doesn't match that wording.
  - **Possible change:** "…from about 20 s to 8 to 9 s, part of that fall load, since…".

Throwaway repositories created: none.

Tool calls:
1. A grep of `report.md` and `_lym/landing/summary.md` for the figures and for load/alone wording. My context lacked both: the description's text, and every other place in the study that states the figures or talks about load.
