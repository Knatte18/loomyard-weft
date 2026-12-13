---
round: 1
ledger:
  - key: codex-default-writable-roots-miss-agent-go-caches
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: tenter-network-doc-keeps-env-names-policy-sets
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: autorun-readonly-wording-exceeds-root-coverage
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: credential-test-misses-reaching-grant-forms
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: overview-tenting-line-omits-cache-creation
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 opened five keys.

The gating one is Codex's default writable root, which did not follow the shipped policy's move of the Go caches to `~/.cache/lym-agent/`.
The other MEDIUM is `docs/tenter-network.md`, whose env block keeps `GOCACHE` and `GOMODCACHE` although the shipped policy now sets them.
The rest concern the reach of wording and of one test: the autorun read-only claim, the credential-directory test, and the `internal/tenting/` package line in `docs/overview.md`.
