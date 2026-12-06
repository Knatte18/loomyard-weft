---
round: 1
focus:
  - "internal/farmserve/launch.go startInNamespaces: does every caller of its result still behave with the two-%w error (errors.Is/As, string matching on the probe's or the run's error text, a refusal check such as refusesUserNamespace applied to the combined error)? Does the success and non-refusal path return exactly what it did before?"
  - "Scope against the amended entry's `No test seam` decision: it ships only the change that reports the nested attempt's error beside the fallback's and keeps the TestStartProbes row as a passing guard, with no other fix. Does anything in the diff beyond that, such as the lymbin `StartUnprivilegedFarm` helper, the `StartInNamespaces` export, the PATTERN.md and pattern/PATTERN-test-isolation.md edits, or the doc.go line, fall outside what that decision licenses or what the entry's Decision section asks for?"
  - "Root-Cause trailer on 764762e41: does it name the defect the diff removes (the nested start's error replaced by the fallback's), and is the no-test-seam case handled as the record's `No test seam` entry says, given the new TestStartInNamespaces?"
  - "Test economy for internal/farmserve/launch_test.go and the new TestStartProbes row: does TestStartInNamespaces hold cases beyond what broke or is critical, and does the new unprivileged probe row duplicate the coverage of `SeptimsSetupPasses`? Name the covering test for any redundancy finding."
  - "internal/testkit/lymbin/farm_linux.go: does the `startFarmProcess` refactor leave `StartFarm` identical in attributes, cleanup and failure message, and is `StartUnprivilegedFarm`'s `tb.Fatalf` text, which still says the test needs a host that allows an unprivileged user namespace, accurate for a process that starts in none?"
  - "PATTERN.md and pattern/PATTERN-test-isolation.md edits: does the one-line entry in PATTERN.md stay consistent with the background document, and does the diff's wording name tooling (LoomYard, board, decision record) anywhere in repository docs or comments?"
---

Round 1 focus: the behavior change is small, so the review leans on the error-wrapping contract and on scope and test economy against the amended entry.
