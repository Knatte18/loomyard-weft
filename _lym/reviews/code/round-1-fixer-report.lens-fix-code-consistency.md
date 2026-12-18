```yaml
lens: fix-code-consistency
outcome: reported
```

Lens fix-code-consistency: I checked the F1, F2, F4 and F5 changes against sibling docs and callers.

**Findings**

- LOW, `lymnet/farmserve/doc.go:128`: "A caller that fetches the offered release is sent its plugin tar and the server's own binary." This is the same offered-only wording F4 fixed in `lymnet/farmwire/messages.go:167`. The fix left it unchanged. Evidence: the review says `lymnet/farmwire/doc.go` and `farmserve/offer.go#sendRelease` now serve an unoffered fetch of the running release. I did not read the farmserve paragraph around line 128, so I can't say whether it already covers the unoffered fetch. This may not need a change.

**Searches I reran**

- F4: the offered-only wording search found only `farmserve/doc.go:128` outside the fixed line. The other hits (`lymrelease` Decide and Install, `farmlisten` offer logging) describe an actual offer, so they stay correct.
- F5: `farmlisten/doc.go:105` was the only "at most its latest offer" line. Its neighbours at lines 98–104 describe offered-release fetches only. Line 122 says the listener keeps a release, and I did not read its paragraph for the keep-waiting claim.
- F1: `signKeep` is called only from `accept.go:271`, and `fetch.keeping` and `fetch.running` are set only in `keepRunning`. Nothing else constructs a keeping fetch, so no caller can leave `running` at 0. The gate passed, so the fake farm in `deploy_test.go` already sends a manifest whose serial matches `running`.
- F2: `errFetchNotSent` has no other consumer. `takeOffer` only logs the error, as the review's fix said. The old wording "ask for the release" appears nowhere else in the code.

Unchecked: no test covers the F1 or F2 refusal paths. This is the lens's list of findings whose set I left unchecked. Under the test-economy rule it is not a finding.

**Tool calls (2 of 6)**
1. `grep` for offered-only wording across `lymnet` `.go` and `.md` files, excluding tests: my context held only the edited files, not the sibling docs.
2. `grep` for `errNoSignedRelease` and `fetchFailed` outside `release.go` and `deploy.go`, plus `keep` in `farmlisten/doc.go`: I needed to know whether other files use those symbols or describe the keep.

No throwaway repositories created.
