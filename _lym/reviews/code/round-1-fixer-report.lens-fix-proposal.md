```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's F1 and F2 proposals as carried out in `_lym/landing/summary.md`.

no findings

I tried these cases against the two proposals, using what was already in context:

- **The split at 20:18Z:** the re-exec at 20:17:58Z was made by the old binary, so it belongs with the 75. The 23 later ones all ran before the five-minute bound.
- **Hold lengths:** 207 s less the 26 s deploy is about 3 minutes. 321 s less the deploy and up to two probe intervals is 3m55s to 4m55s. 339 − 26 − 300 is 13 s, which supports "about 15 seconds".
- **Several landings before one re-exec:** pairing with the last landing still works for the new bound, because a further deploy starts a fresh bound.

Tool calls made: none.
