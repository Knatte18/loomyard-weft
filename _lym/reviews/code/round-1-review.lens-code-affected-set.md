```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced everything outside the changed lines that the diff's changed signatures, frames and behaviour reach, and found two stale doc comments.

**Per change, the set found and whether it is covered**

- **`Deploy.keep` signature change** (`machine, signed` became `signed, lym, pluginTar`) and the new `heldParts`.
  - Callers: `keepServed` (`deploy.go:290`), `checkDeploy` (`deploy.go:599`) and the new `keepFetched` (`deploy.go:403`).
  - A grep found no other caller and no test calling it.
  - Covered.
- **`lymrelease.CheckParts` (new export).**
  - Caller: `keepFetched` only, so it is reachable from `main` (PATTERN-test-only-code holds).
  - No lymrelease doc names it.
  - Covered.
- **Farm answer to an unoffered `ReleaseFetch`** (`offer.go` `sendRelease` sends a `FrameReleaseOffer` ahead of the chunks; the new `connection.offered` field).
  - Docs: `farmwire/doc.go:146-148` (updated), `farmserve/doc.go:129` (updated), `connection.go` mu comment (updated), `docs/gate-farm.md:356-367` (updated).
  - Frame type doc `farmwire/messages.go:167`: **not covered** (F1).
- **Caller's keeping fetch** (`signKeep`, `releaseFetch.keeping/signed/sign/add`, `keepRunning`, `takeInTurn`, the `claimOffer` dedup by kind).
  - `accept.go` control comment: updated.
  - `farmlisten/doc.go` Deploy paragraph (121-124, 131): updated.
  - `farmlisten/doc.go` offers paragraph (100-105): **not covered** (F2).
- **`report` push branch now going through `fetchToKeep`.**
  - `report` doc comment: updated.
  - `docs/gate-farm.md`: updated.
  - Tests: the new `deploy_test.go` and the `farmlive` step.
  - `update_test.go`'s push test sets no `Deploys`, so its behaviour is unchanged.
  - Covered.
- **Repository rules.**
  - No declared PATTERN changes.
  - No `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailer is needed or present; the single commit's message matches the diff.
  - `deploy.go` is 749 lines, inside PATTERN-file-length.
  - lymnet imports stay inside PATTERN-network-module.
  - No JSON record shape changes.
  - PATTERN-gate-farm's background names no offer or fetch rule.
  - Covered.

**Findings**

- **F1.** LOW, consistency, `lymnet/farmwire/messages.go:167`.
  - The `ReleaseFetch` doc says it asks for "the parts of the offered release with the serial it names".
  - The diff makes a fetch of the running release unoffered a supported request, which `farmwire/doc.go:146` now describes.
  - Fix: name the offered or running release.
  - Evidence: `messages.go:167`; `farmwire/doc.go:146-147`; `offer.go:58-67`.
- **F2.** LOW, consistency, `lymnet/farmlisten/doc.go:102,105`.
  - Line 105 says "One farm has at most its latest offer waiting". `claimOffer` now dedups only within a kind (`release.go:160-162`), so one farm can have an offer and a keep waiting.
  - Line 102 says "The farm's offer at its next connection fetches again". A failed keeping fetch instead sets `fetchFailed` and is not retried for the listener's life (`deploy.go:358`, `deploy.go:310`).
  - Evidence: `doc.go:100-105`; `release.go:156-168`; `deploy.go:306-312`, `352-358`.

**Tool calls**

1. A grep for callers of `keep`, `keepServed` and `heldParts`, and for docs naming the fetch or offer. The context had the diff but not a repo-wide caller search.
2. A grep of the `ReleaseFetch`/`ReleaseOffer` type docs and of the offer/fetch lines in the `farmlisten` doc, the PATTERN-gate-farm background and `docs/gate-farm.md`. The context had not read the type declarations or those docs.
3. A read of `farmlisten/doc.go:94-117` and `farmwire/messages.go:155-175`, to read the stale wording in full.

I created no throwaway repositories.
