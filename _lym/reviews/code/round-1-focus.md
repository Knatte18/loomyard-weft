---
round: 1
focus:
  - "internal/beamcli/status.go and internal/battencli/dobbyreads.go: does `lym beam status -vv` state whether the run listing was built by the command or read from the dobby's saved record, and the record's age, on every path, including a missing, unreadable or stale record and a prime with no live dobby?"
  - "The way to force a freshly built listing (internal/beamcli/status.go, internal/battencli/cli.go, internal/dobbyengine/listing.go, view.go): does the forced path build the listing itself and start the git work, and does the default path keep its behavior when the option is absent?"
  - "internal/beamcli/cli.go to status.go move (a20626224): is the moved code unchanged apart from what the answer key asks for, with no dropped function, flag or help text?"
  - "contracts/stencils/loom/loom-rubric-code-review.md and loom-rubric-discussion-review.md: do the added rules require evidence that a prescribed or offered measurement exercises the changed path, without dropping, weakening or contradicting an existing rule, and do they name no tooling in a way the repository does not hold as its own subject?"
  - "Tests (internal/battencli/dobbyruns_integration_test.go, internal/dobbyengine/passes_test.go, internal/beamcli/dobbydeps_integration_test.go): does a test catch a break of the new source and age statement or the forced build, without duplicating an existing test, and does any changed assertion keep checking what its name states?"
  - "cmd/lym/filelength_test.go drops a line, and internal/beamcli/doc.go and internal/dobbyengine/doc.go change: does the diff stay within the file-length and doc rules of the repository's constraints document, and does the doc text match the code as the diff leaves it?"
---

The focus follows the answer key's three asks and the code that carries them; commit trailers were not checked in this seed pass.
