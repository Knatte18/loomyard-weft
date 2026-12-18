```yaml
lens: repo-invariants
outcome: reported
```

Lens: repo-invariants. For each card I checked three things: test seams, doc text the card makes false, and card order. All three hold on every card except one LOW tier-placement gap.

**Per card**
- **Card 1 (tailnet-status)**
  - Seams: no reflective seam test covers the new types. Held.
  - Tier per file: broken (LOW, below). It creates a tier0 test and a tier3 test in `lymnet/tailnet` but names only `testmain_test.go`.
  - Docs: `networkLayerPackages`, the network-module background and the stand-ins background are all edited. Held.
  - Order: `staleLayerFailures` is satisfied because the card creates Go files in `tailnet` (`cmd/lym/networkmodule_test.go:94-131`). The test-only-code guard runs only at upkeep (`cmd/lym/testonlycode_linux_test.go:105` `//lym:only upkeep`), so a function with no caller yet passes the card gate. Held.
- **Card 2 (offer-public-data)**
  - Docs: the `ReadOffer`, `MakeOffer` and offer `Long` texts are edited. `internal/peercli/cli.go:155` ("It needs a release key this machine trusts") is covered by the `newCommand` edit. Held.
  - Order: `Approve` keeps `requireTrust` until card 5, and the row change matches that. Held.
- **Card 3 (pairing-code):** comes after card 2. Doc edited. Held.
- **Card 4 (pending-store):** the lym-files background gets `PeerPendingName`. Doc edited. Comes after card 2. Held.
- **Card 5 (approve-from-pending)**
  - Docs: `peerengine/doc.go` is edited.
  - `lymnet/lymrelease/doc.go:22-25` describes the pin generically and lists no writer, so the new `WritePin` caller in `Approve` makes nothing false.
  - Held.
- **Card 6 (package-lines-name-peer-start)**
  - No reflective test covers `FarmConfig`.
  - Within card 6's own `.go`/`.yaml` search scope, `apt-get` lines in docs and `pattern/` show up only in `internal/machinesetup/doc.go`, which is outside its scope. The focus item's wider search over every file type was not run here; it is the handler's.
  - Held.
- **Card 7 (hub-facts-reader)**
  - Order: the `peerservice` package exists with Go files once card 7 lands, so the layer test's stale check holds.
  - `netkit` importing `peerservice` is allowed, since `testkit` is placed by name.
  - Tier per file: the new tier1 `TestHubFacts_…` in `cmd/lym` gets no named file. This is part of the LOW finding.
  - Held otherwise.
- **Card 8 (offer-exchange)**
  - Seams: `TestDecodePairing`'s reflective `FieldNames` row and the `//lym:seam` markers for `PeerHello` and `PeerOffer` are listed (`lymnet/farmwire/pairing_test.go:38-42,242`). Held.
  - Route test: `RequireNoStale` is satisfied because `peerservice` imports `farmwire` in this card. Held.
  - Wakeups: the file joins `unboundedWaitFiles`, and the background is extended. Held.
  - Tier per file: broken (LOW). It creates a tier0 test and a tier1 test in `lymnet/peerservice` with no files named.
- **Card 9 (peer-service-discovers)**
  - The new `Host.HubFacts` field is covered by no reflective test (`NumField` appears only in farmwire's pairing test within `lymnet` and `cmd/lym`).
  - The farm layer importing the network-layer `peerservice` and `tailnet` packages is allowed. `farmserve/doc.go` is edited.
  - Held.
- **Card 10 (release-link)**
  - The `PeerLink` seam marker is listed.
  - `peerservice` importing `farmlisten` and `lymrelease` stays inside the network layer (`networkLayerPackages` lists both).
  - The lym-release and lym-files backgrounds are edited.
  - The new `internal/farmlive` test file is not named; that package's convention is `*_integration_linux_test.go`.
  - Held, apart from the file name being left open.
- **Card 11 (approve-by-pairing-code)**
  - `golang.org/x/term` is already required (`go.mod:23`), so no `go.mod` target is needed.
  - `ptykit` has Linux and other builds.
  - The shellguard `peer-grant` row still refuses `lym peer approve` with no `--offer` (`internal/shellguard/doc.go:109`), so no doc is made false.
  - Held.
- **Card 12 (peer-join):** comes after cards 8, 10 and 11. `peercli/doc.go` is edited. No shellguard row covers `join`, which matches its strand rule. Held.
- **Card 13 (docs-glossary-pattern):** the `pattern/PATTERN-gate-farm.md:49-51` approval clauses stay true under the plan. Comes after card 12. Held.

**Findings**

1. **LOW, consistency** — `_lym/plan/01-tailnet-status.md` (Create list) and `_lym/plan/08-offer-exchange.md` (Create list). Each card creates package tests of two tiers without naming their test files:
   - card 1: `TestTailnetStatusHoldsDiscoveryToItsOwnUsersUntaggedPeers` (tier0) and `TestContract_TheRealTailscaleStatusCarriesTheFieldsDiscoveryReads` (tier3);
   - card 8: `TestDiscoveryBindsOnlyTheTailnetAddressesItReadAndAnswersOnlyItsOwnUser` (tier0) and `TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending` (tier1).

   PATTERN-test-speed requires that "The functions of one test file name one tier" (`pattern/PATTERN-test-speed.md:28`), and its scan enforces it. The plan leaves the split to chance; the same is true of the new tier1 tests of card 7 (`cmd/lym`) and card 10 (`internal/farmlive`). Fix: name a separate test file for each tier on each card, for example `lymnet/tailnet/status_test.go` and `lymnet/tailnet/contract_test.go`, and `lymnet/peerservice/discovery_test.go` and `lymnet/peerservice/meeting_integration_test.go`.

**Tool calls**
1. Searched for reflective and seam tests and lymnet's tier conventions, and listed `internal/farmlive`: the reading did not cover the seam scans.
2. Looked for tier file-naming scans and read the PATTERN-test-speed per-file tier rule: the background had not been read.
3. Searched docs and code for text about offers, approval and the trust refusal: needed to find doc text the plan would make false.
4. Read the approval, offer and pin lines of the pattern backgrounds: those backgrounds had not been read.
5. Searched docs and pattern for `apt-get` and read the wait-scan rule in `daemonwakeups_test.go`: needed to check card 6's doc scope and card 8's `unboundedWaitFiles` entry.
6. Checked the test-only guard's upkeep tag, `golang.org/x/term` in `go.mod`, shellguard's peer rows, and the pin docs and `WritePin` callers: these were the remaining order and doc checks.

I created no throwaway repositories.
