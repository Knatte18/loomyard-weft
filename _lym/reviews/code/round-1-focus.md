---
round: 1
focus:
  - "cmd/testtiming/redundancy.go runRedundancyCapped with internal/proc/memorycap_linux.go runMemoryCapped: trace what happens when the kernel OOM-kills a child of the capped process (a go build or the timing go test run) and not the capped process itself. RunMemoryCapped returns only killed, not treeKilled: settle what the outer run reports, whether a report can still be written from partial results, and whether the doc comments and change description hold for that case."
  - "The host without a scope (RLIMIT_DATA fallback), against Goal item 2: settle what an 8 GiB per-process data limit actually bounds there, how the 2 GiB per-test cap composes with the inherited limit, and whether the package doc, the runRedundancyCapped comment and _lym/landing/summary.md claim no more than that."
  - "Process lifetime across the self-restart: settle what happens to the capped child and the machine-wide lock when only the outer process is signalled or killed, and on a terminal interrupt, in both the scope and the fallback path."
  - "The per-test capped scopes started from inside the capped run: check that the claim that each runs outside the 8 GiB cap holds in the code, and how redundancyRunMemory's sizing rationale (including the agent pane cap comparison) is supported."
  - "_lym/landing/summary.md Check by hand, against the parent's added decision in the record: check that the command and its flags exist, that `/usr/bin/time -v` over `go run` reports the figure the text asks for both before and after the self-restart, and that the statement about the scope staying under 8 GiB can be observed by that step."
  - "Tests: check what TestCappedRedundancyCommand leaves untested in the kill and exit-status reporting of runRedundancyCapped, and whether the tests of both changed packages, cmd/lym's spawn allowlist included, were run."
---

Seed pass: no round has been judged yet. The entries are questions to settle, drawn from the diff
`dea5cc2561e9c678fca4dd682bd55cec8800117c..HEAD`, the decision record and the change description.
