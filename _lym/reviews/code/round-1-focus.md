---
round: 1
focus:
  - "internal/farmlisten/npmlock.go: does entry selection match D13 for every key shape (node_modules/ segment at any depth, root, workspace, link, inBundle), for os/cpu/libc lists including negated values and the Go-to-Node arch names, and does each required local cause (absent lock, version 1, non-registry source, no sha512, 401/403 fetch) name what D13 says it names?"
  - "internal/farmlisten/npmlock.go and internal/farmwire/dependency.go: package names, versions, URLs and digests come from the lock file. Is each validated before it becomes a fetch URL, a file name or a path, is a fetched tarball checked against its sha512 before it is sent, and what happens on a partial or failed fetch or when two entries share a digest or a name and version?"
  - "internal/farmlisten/dependencies.go and internal/farmlisten/uvlock.go: did moving shared fetch or selection code out of the uv-lock path change uv-lock's behaviour, causes or error handling?"
  - "internal/farmserve/node.go, language.go and runner.go: does the layout, held marker, markUsed and trim follow D14, and does the run-preparation method run before the run's first command on every path, including a kept build tree and a reused temp directory, with its failures handled and the shared content directory only read?"
  - "internal/farmserve/npmlock_integration_test.go and internal/farmlisten/npmlock_test.go: do they hold what the two acceptance criteria list (read-only shared directory, no network, documented build run twice, workspace nested dependency, other-platform skips), and is the recorded lock a real npm recording named with its tool versions as Constraints requires?"
  - "docs/gate-farm.md, docs/languages.md, internal/gatecli/farmdoc.go, internal/langtable and pattern/PATTERN-sole-parsers.md, plus _lym/landing/summary.md: do they agree with the code, do they follow the repository's own rules, and is the Merge danger call right given the wire Version fold and what an older farm or hub binary does with an npm-lock dependency?"
---

Seed focus drawn from the decision record, the range's file list and its commit messages.
The diff itself has not been judged.
