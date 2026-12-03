```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set. I searched for sites that still say bug notes are excluded from the every-other-note release.

**Finding 1 — LOW.** `_lym/landing/summary.md:9` still reads "A new section, Releasing every other note, covers every note not labelled `bug`."
- After the F1 fix, that section also takes a bug note still a note past `beam.triage_wait_h`.
- The Design decisions bullet was rewritten, but this line was not.
- It now contradicts `contracts/orchrole/role-autonomy.md:179-185` and the rewritten bullet.
- Evidence: the grep hit above. No other site in `contracts`, `internal` or `_lym/landing` carries the old exclusion wording.

I left nothing unchecked.

Tool calls: one grep over `contracts`, `internal` and `_lym/landing` for the old exclusion wording. My context did not hold the other files in those directories, so I could not rule out a stale site there without it.
