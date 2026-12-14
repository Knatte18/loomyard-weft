---
round: 2
entries:
  - key: lease-to-other-build-farm-never-answered
    status: closed
    finding: F18
    reason: "No fix commit, plan fix uncommitted in weft over 5ba2ae45e1: card 2 lists hub.newRelay under Edit, refuses a lease while BuildDown is set (after ReleaseDown, ahead of Down), and its subtest asks for a lease and checks both builds."
  - key: migration-store-strands-held-listeners
    status: closed
    finding: F19
    reason: "Uncommitted weft plan fix over 5ba2ae45e1: cards 3 and 5 signal each store and serveRuns re-offers on it; card 4 closes a push of the running release without refusing and closes a failed migration store after updateRetryAfter; card 5's test keeps a pin-only listener connected across the store."
  - key: releasekit-handwritten-plugins-record
    status: closed
    finding: F20
    reason: "Uncommitted weft plan fix over 5ba2ae45e1: card 2 creates the installed_plugins.json recording with its source in doc.go, RecordPlugin only copies it, Plugin returns its ref, and a tier0 assertion and a tier3 contract test read it."
  - key: lym-release-pattern-misses-unverified-exceptions
    status: closed
    finding: F21
    reason: "Uncommitted weft plan fix over 5ba2ae45e1: card 8's outside-the-rule section names the farm holding no release and the pre-change farm installing without verification, and PATTERN.md keeps the declared line."
---
