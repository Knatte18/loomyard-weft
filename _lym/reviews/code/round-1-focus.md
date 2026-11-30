---
round: 1
focus:
  - "Inherited GOFLAGS: trace every path that reaches runTierCommands (agent session, a HolderEnv child such as card verify or drift step, nested gate run, detached run, tier env) and settle whether an earlier-added -count=1 stays after TierCacheKeyFlag and turns test_cache off, and whether the code and docs account for it (internal/gateslot/pool.go, internal/gatecli/tierrun.go)."
  - "Leak of the -skip flag: GOFLAGS is inherited by every child of a caching tier, including nested go test, go build, go vet and nested gate runs. Settle whether any of them behaves differently or ends up sharing or losing a cache entry."
  - "Effective cache reuse: check against cmd/go's tryCache and testflag.go whether the injected flag is part of the cache key and cacheable, and whether anything the gate varies per run (environment variables or files the tests read, prebuilt lym, shared build outputs, temp directories) bears on the reuse the answer key asks for."
  - "Consumers of go-json output: settle whether the counter, run reports, timing or budget checks and the hang watcher handle replayed (cached) package results correctly, including cached elapsed times and packages that are never linked."
  - "Callers that ask for a real run: read what --no-carry, carry: false and the hardening call (internal/loomcli/hardenwiring.go, internal/gatecli/green.go) promise, and settle whether a replayed go test result under test_cache keeps that promise, and whether leaving test_cache out of the green fingerprint is right."
  - "Docs and comments that describe -count=1 as applying to every tier, or that count or list the tier keys (config help, templates, package docs, docs/): settle whether each still holds after this diff."
---

Seed pass: the range is the two commits over 4c3419960, touching `internal/gateslot` and `internal/gatecli`.
Turning the key on for tier0 and measuring cache growth appear in the board entry's `## Idea`;
the change description treats both as work after landing, so check the diff's scope against that entry.
