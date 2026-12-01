---
round: 1
focus:
  - "internal/farmlisten/bootstrap.go and accept.go: does the bootstrap request serve only binaries a pairing of this hub named, by SHA-256, carry no token, and reject malformed or path-like digests and oversized requests?"
  - "internal/gatecli/pair.go start script: does it strip CRs, try the installed server with --probe, then the kept previous binary, stop with the cause and a key press on a machine failure before any fetch, and fetch from the first answering candidate to a temporary name, check sha256sum and --probe before rename and exec, and delete a failed answer and try the next candidate?"
  - "internal/gatecli/pair.go: is the pairing handed on stdin, never argv, and is the script written root-only (mode 0700, directory root-only), with the token never in the shortcut target?"
  - "internal/farmserve/handoff.go and serve.go: is the lock taken before anything else, is the handoff socket root-only, does a start finding the lock held hand its pairing over and exit without sweeping live runs, and does a pairing of another handshake version drain the running server while the handing start waits for the lock?"
  - "internal/farmserve handoff and drain paths: look for races, unhandled error paths, leaked sockets or goroutines, and wakeups that break the once-a-second and idle backoff rule."
  - "internal/farmwire pairing and messages: is the handoff message frozen with the handshake version and does the pairing format change keep older stored pairings readable?"
  - "Paths and process rules: are new paths named only in internal/lymdirs, and are spawns logged and waited on, per the record's constraints?"
  - "Tests against the acceptance criteria: does each of the two D2 tier1 criteria have a test that checks it, and do the new tests duplicate existing coverage, or use tautological expected values?"
  - "docs/overview.md and doc comments: do they name the tooling that wrote the change, or claim behavior the diff does not make?"
---

Seed focus from the decision record's D2 and acceptance criteria and the diff stat.
