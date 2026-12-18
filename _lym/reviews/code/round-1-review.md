---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/farmlisten/release.go#signKeep
    summary: A keeping fetch takes any release offer of its farm as its signed manifest, so a re-offer of a newer stored release arriving first fails the keep and sets fetchFailed for the listener's life.
    fix: "Add a field `running uint64` to `releaseFetch` beside `keeping`, set in `keepRunning` (lymnet/farmlisten/deploy.go) together with `fetch.keeping = true`. In `signKeep`, after decoding `offered`, decode `offered.Manifest` into a `lymrelease.Manifest` with `json.Unmarshal` and return false when that fails or its `Serial` differs from `fetch.running`, so such an offer falls through to `h.offers.Go` in `control` as an ordinary offer."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/farmlisten/deploy.go#keepRunning
    summary: A failed send of the ReleaseFetch, which means the connection broke, is judged a failed fetch and sets fetchFailed, because held.lost closes only once the read loop has ended in drop.
    fix: "In lymnet/farmlisten/release.go add `var errFetchNotSent = errors.New(\"farmlisten: the release fetch was not sent\")` and have `awaitParts` return `fmt.Errorf(\"%w: %w\", errFetchNotSent, err)` when `sendMessage` fails. In `keepRunning`, treat `errors.Is(err, errFetchNotSent)` the same as the `<-held.lost` case: log at Info and return without setting `link.fetchFailed`. `takeOffer`'s handling of the error is unchanged, since it only logs it."
  - id: F3
    severity: LOW
    class: decision
    origin: lens:code-correctness
    location: lymnet/farmlisten/deploy.go#keepFetched
    summary: A keep that finds the peer's deploy lock held returns nil and closes the connection, so every following Hello fetches the whole release again until the other hub releases the lock.
    fix: "Choose one. (a) Accept the repeated fetch, bounded by the other hub's deploy and check, as the change description states; then add a sentence to the `keepFetched` doc comment saying the next connection fetches again. (b) Take the lock with `d.lock(h.deployCtx, true)` in `keepFetched`, so the keep waits for the other deploy; this holds the hub-wide offer claim, and so every other farm's offer, for that deploy's length."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: lymnet/farmwire/messages.go:167
    summary: "The ReleaseFetch doc comment says it asks for the parts of the offered release, but a fetch of the running release unoffered is now a supported request."
    fix: "Replace the line with `// ReleaseFetch asks for the parts of the release with the serial it names: an offered release, or the one the farm runs.`"
  - id: F5
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: lymnet/farmlisten/doc.go:105
    summary: "The package doc says one farm has at most its latest offer waiting, but claimOffer now keeps an offer and a keep of one farm waiting side by side."
    fix: "Replace the line with `// One farm has at most its latest offer and one fetch of its running release waiting, and a farm that is lost has none.`"
---

### [LOW] A foreign offer is taken as the keep's signed manifest

**Location:** `lymnet/farmlisten/release.go#signKeep`

**Issue:** `signKeep` hands every `FrameReleaseOffer` of the held farm to a keeping fetch that has no manifest yet.
The farm's `running()` reads the stored release (`lymnet/farmserve/release.go:153`), and storing a release re-offers it to each connected caller (`lymnet/farmserve/connection.go:285`).
If another hub pushes a release newer than this caller's while the keep waits for its answer, that offer becomes the manifest.
`keepFetched` then fails on the serial check, `fetchFailed` is set, and the newer offer is never taken as an offer.
The window is narrow, so this is LOW.

### [LOW] A broken connection on the fetch's send sets fetchFailed

**Location:** `lymnet/farmlisten/deploy.go#keepRunning`

**Issue:** `awaitParts` returns at once when `sendMessage` of the fetch fails (`release.go:224`).
`held.lost` is closed only in `drop` (`accept.go:401`), after the read loop ends, so `keepRunning`'s non-blocking select can miss it.
A connection that drops at that moment then makes this listener push over the link without a swap back for its life, which is the outcome the task removes.

### [LOW] A held deploy lock makes each Hello fetch the release again

**Location:** `lymnet/farmlisten/deploy.go#keepFetched`

**Issue:** `if err != nil || !locked { return err }` returns nil on a busy lock, and `keepRunning` closes the connection without setting `fetchFailed`.
Every Hello while another hub holds the lock moves the whole plugin tar and lym again.
The change description calls this intended.
Both remedies cost something, so it is raised as a decision.

### [LOW] ReleaseFetch's doc names only an offered release

**Location:** `lymnet/farmwire/messages.go:167`

**Issue:** The type doc says it asks for the parts of the offered release, while `lymnet/farmwire/doc.go` and `lymnet/farmserve/offer.go#sendRelease` now serve an unoffered fetch of the running release.

### [NIT] The package doc's one-waiting-offer sentence is stale

**Location:** `lymnet/farmlisten/doc.go:105`

**Issue:** `claimOffer` now replaces a waiting entry only of the same farm and kind (`release.go:160-162`), so an offer and a keep of one farm can wait together.

## Rejected

- lens:code-affected-set F2, `lymnet/farmlisten/doc.go:102` part: that line sits in the paragraph on fetching an offered release to install, which still fetches again at the next connection; the keep's fetch is described in the Deploy section.

## Holistic notes

The diff builds every goal point of the board entry: the farm answers an unoffered fetch of its running release with the offer first, the caller verifies, checks the parts and keeps the release, the next Hello deploys over the login, and a farm of the base build, whose `sendRelease` sends the chunks alone, ends the keep at the first chunk and is pushed over the link.
The farmlive step's `serveStarted` waits on the deploy's `Start`, so it proves the deploy after the keep goes over the login.
The fake farm in `deploy_test.go` sends what the base commit's farm sends for an old-farm fetch.
Verify, serial-mismatch, `CheckParts` and busy-lock refusals have no row.
Under the test-economy rule a missing refusal row is no finding unless it guards something critical, and none of them lands code on the farm, since each keeps nothing.
The change description says its tests were not run, and the rubric's unrun-tests list is `none`, so no finding arises there.
The `two-way` door holds: no frozen frame changes shape, and an earlier caller never sends an unoffered fetch.
