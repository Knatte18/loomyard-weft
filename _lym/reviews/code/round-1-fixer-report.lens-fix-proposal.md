```yaml
lens: fix-proposal
outcome: reported
```

No findings. Every remaining hit is a measurement report, which the prose rules exempt.

Findings, by finding id:

- **F2:** every deleted-test citation in `pattern/` is gone. The only hits for the deleted names are historical measurement reports under `docs/research`, and `TestOriginCodeTip_ReadsTheMachineThroughTheInstalledCodec` in `fabriccli`, a different, live test.
- **F3, F5, F6:** I built no concrete case where the proposed change is wrong.
- **F7:** `spawnDetachedPushFn` is still reassigned nowhere in tests. `commit.go:49` now reads "is a package-level test seam", though no remaining test swaps it. The doc comment is stale in the other direction: it names a seam no test uses. This is LOW, and the fix did not worsen it. The `refill` field in `destroy.go:1307` is likewise set by no test now (`destroy.go:1366` only reads it). It is now dead code, which is outside this review's scope.
- **F8:** the new `hub.go:441` wording "A broad engine test's pairs are created by the verb under test" is looser than the old text, but not wrong. The next sentence's "those tests" still reads fine.

Tool calls:
1. Grepped Go sources for `spawnDetachedPushFn` and `refill`, to check whether the seam comments still describe real uses, which my context lacked.
2. Grepped the repo for the deleted test names, to check for stale citations beyond the files F2 named. It was the same call as the first.

I created no throwaway repositories.
