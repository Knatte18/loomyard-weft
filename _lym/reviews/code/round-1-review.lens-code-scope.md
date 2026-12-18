```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points and checked that every goal point is built.

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries and no rulings. The goal points under `## Goal` are:
- **G1:** add a way for the caller to fetch and keep the farm's running signed release (manifest, signature and both parts) through the existing release fetch.
- **G2:** after that, the first deploy to such a farm goes over the login, with a swap back.
- **G3:** stay compatible with farms whose build does not answer the request.

**Per change:**
- **C1, farm answers an unoffered fetch with the offer first.** `lymnet/farmserve/offer.go` `sendRelease` sends the offer when the fetch was unoffered, `offerRelease` records `c.offered`, and `connection.go` adds the `offered` field. Traces to G1.
- **C2, caller takes the offer as the fetch's signed manifest.** In `lymnet/farmlisten/release.go`: the `releaseOffer.keep`/`running` fields, `takeInTurn`, the kind-aware dedup in `claimOffer`, `signKeep`, `releaseFetch.keeping`/`signed`/`sign`/`signedRelease`, the keeping guard in `add`, and `errNoSignedRelease`. Also the `signKeep` hook in `accept.go` `control`. Traces to G1.
- **C3, start, run and keep the fetch.** In `lymnet/farmlisten/deploy.go`: `fetchToKeep`, `keepRunning`, `keepFetched` and the `deployLink.fetchFailed` field. Also the `fetchToKeep` call in `update.go` `report`, which closes the connection so the next Hello deploys. Traces to G1, and G2 through the next Hello reaching `deployRelease` once a release is kept.
- **C4, `Deploy.keep` takes part paths and `heldParts` is added.** This changes the call sites in `keepServed` and `checkDeploy`. It is forced by C3, which keeps a release from fetched spool files rather than the held release.
- **C5, `lymrelease.CheckParts`.** Traces to G1: the fetched parts are checked against the manifest before they are kept, which makes it a verified signed release. Forced by C3.
- **C6, old-farm fallback.** `errNoSignedRelease` ends the fetch when the first chunk arrives with no manifest, then `fetchFailed` is set, and later Hellos push over the link. A farm that answers nothing hits the fetch bound and ends the same way. Traces to G3.
- **C7, docs.** `docs/gate-farm.md`, `lymnet/farmlisten/doc.go`, `lymnet/farmserve/doc.go` and `lymnet/farmwire/doc.go`. Forced by C1, C2, C3 and C6, whose behaviour these docs describe.
- **C8, tests.** The new `lymnet/farmlisten/deploy_test.go` and the closing step added to `internal/farmlive/update_integration_linux_test.go`. Forced by C1, C2, C3 and C6.

**Per decision:**
- **G1** is built by C1, C2, C3 and C5, with C4 forced.
- **G2** is built by C3 together with the existing `deployRelease`. The farmlive step shows it: the step waits on the deploy's `Start` through `serveStarted` after the keep of release 30 (`internal/farmlive/update_integration_linux_test.go:521-527`).
- **G3** is built by C6.

**Findings:** none. Every hunk traces to a goal point or is forced by a change that does, and every goal point is built. No commit in the range carries a `Pattern-Departure:` trailer, and none is needed.

Tool calls: none, since the context already held everything this lens needed. I created no throwaway repositories.
