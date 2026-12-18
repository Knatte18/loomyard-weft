```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency lens over the fixer's change set. Two findings.

**MEDIUM — F3's twin pattern is unchanged.**
- Changed text: `lymnet/peerengine/offer.go:49`, `packageNamePattern`, which now refuses a trailing hyphen.
- The twin is `internal/langtable/machine.go:58`, `debianPackagePattern = ^[a-z0-9][a-z0-9+.-]*$`, which still admits `openssh-server-`.
- The name appears to come from the language rows' system packages.
- Those packages reach the offer through `Config.OfferPackages()` (`FarmOf(...).SystemPackages`). The offer-side check now catches them only at `BuildOffer` and `ReadOffer`.
- The earlier validator was left as it was, so the two disagree. I did not read how `debianPackagePattern` is used.

**LOW — the `peerservice` doc omits the F16 and F17 behaviour.**
- Changed code: `lymnet/peerservice/discovery.go` now closes every link the new status does not admit, and all links when idle. A `Kick` during a dial round now makes the round run once more.
- `lymnet/peerservice/doc.go:39` says a side ends a link only "when its record no longer approves the peer under the link's key".
- It also says nothing of ending links on a status change, so the doc is stale against the code.

Checked and consistent:
- `noteExchange`: both callers are updated.
- `removePending`: its single caller is updated, and its doc comment matches.
- The old `offerPackages` and `farmPackages` names are gone; no references remain.
- `PATTERN-daemon-wakeups.md` now lists `lymnet/peerservice/link.go`, which is already in `unboundedWaitFiles` at `cmd/lym/daemonwakeups_test.go:91`.
- `docs/gate-farm.md` lines 194–195 and 441–442 agree with each other and with the code.
- `linkSilence` and `SetSilence` have no other call site.

Tool calls (2, both read-only shell batches; no throwaway repository created):
1. A batch of greps for the pattern twins, caller sets, doc phrases and `link.go` listings. My context held the edits but not the rest of the repo.
2. A batch of greps over `daemonwakeups_test.go`, `docs/gate-farm.md`, `Silence` in `peerservice`, and `Kick` in `doc.go`. My context did not hold those files.
