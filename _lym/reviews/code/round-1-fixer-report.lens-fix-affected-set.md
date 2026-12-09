```yaml
lens: fix-affected-set
outcome: reported
```

**Lens fix-affected-set: no findings.**

I ran one search over `report.md`, `_lym/landing/summary.md` and `docs/research/README.md` for the old values: `344.77`, `$345`, `178.28`, `$200.93`, the five-minute-lifetime claims, `239`, `102`, `darn run` and `every table`.

- **F1:** `344.77`, `$345`, `$200.93` and `178.28` no longer appear in any of the three files. The only hits for "five-minute lifetime" are the corrected `summary.md:18` and `report.md`'s own multiplier text. The remaining `6.2%` hits are the hub-orch share at `report.md:19`, `:104`, `:227` and `summary.md:11`, which F1 doesn't touch.
- **F2:** the only `239` hits are the `research-index-outcomes` session's turn and Read counts at `report.md:377` and `:392`, which are unrelated. No `102` or `239` compaction figure remains.
- **F3, F7:** `A darn run` is gone from the report, and the method line reads "every table but the sampled fan".
- **Not checked:** F4, F5, F6 and F8 are single-site wording findings, with no set to cover.

I made one tool call and created no throwaway repository.
- Bash `grep -rnE` over the three files: to find leftover stale figures and claims, since my context holds only the edits and not the files' current state.
