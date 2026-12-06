```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix of F1 and F2 covers every site in the set (outcome text, excuse sentences, `not taken` rows).

No findings.

- F1's set is the text that states the tier1 outcome or the old measurement basis. The grep shows the outcome in exactly two places, `docs/research/README.md:453` and `docs/research/speed/test-time-remeasure-2026-12-06/report.md:9`. Both now read "tier1 go test time was cut by", and both open with `open;`.
- No file in the repository, apart from `_bolt`, still holds `not taken` for the tier1 rows, `farm-side gate walls` or `earlier method`.
- I did not check `_lym/landing/summary.md` through this grep, which excludes `_lym` matches only by accident of the pattern. Your context already shows its changed form.
- F2: it is deferred and needs no set search. The summary bullet no longer carries the unverified "290 tier0 cases" tally.

One call made: `grep -rn` over `*.md` in the worktree, excluding `_bolt`, for the old outcome wording and the excuse phrases. Your context held no search of the other markdown files.
