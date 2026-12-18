```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

I traced each changed branch by hand and ran no tests. The fix adds no test of its own.

- **`signKeep` (F1):** The serial filter holds. `Verify` decodes `Signed.Manifest` with `json.Unmarshal` (`lymrelease/manifest.go:62`), so the decode in `signKeep` reads the same bytes the same way. Three inputs behave correctly:
  - An offer of serial 3 with running 3 reaches `fetch.sign` and is taken.
  - An offer of another serial, or one whose manifest does not decode, returns false. It then falls through to `h.offers.Go` in `control`, as the fix intends.
  - A `takeOffer` fetch is never keeping, so `fetch.running` stays 0 and is never read.
- **Existing test:** `deploy_test.go:57` and `:75` send an offer of `running` serial 3, and `:67` checks the fetch asked for 3. The signed row still passes the serial filter. The unsigned row sends no offer and still ends at the first chunk through `errNoSignedRelease`.
- **`errFetchNotSent` (F2):** The new branch in `keepRunning` sits after the `held.lost` select. Input: the fetch send fails and `held.lost` is still open. `awaitParts` returns `fmt.Errorf("%w: %w", errFetchNotSent, err)`, `errors.Is` matches, and `keepRunning` logs and returns without setting `link.fetchFailed`. `takeOffer` only logs the error, so its caller is unaffected. `%w: %w` needs Go 1.20 or later, and `deploy.go:746` already uses it.
- **Minor stale text, not a finding:** the `keepRunning` doc comment says "A fetch that fails while the farm stays held marks link". It does not name the not-sent case as an exception.
- **Throwaway repositories:** none created.

Further tool calls:
1. Bash `grep` of `json.Unmarshal` and `Verify` in `lymrelease`, and of `Serial` and `FrameReleaseOffer` in `deploy_test.go`. My context did not hold `Verify`'s manifest encoding or the test's offers.
2. Read `deploy_test.go:40-89`, to see how the fake farm builds its offer.
