---
round: 2
focus:
  - "In internal/gatecli/nocode.go (withoutCode) and scopeInvocations, in a repository that holds no code: for each way of naming a scope (explicit targets, scope marked, --card, a key of scope all), which tier commands run, and does a named target that matches nothing still turn the gate red? planparser.CardPackages can name a directory that is not on disk. Check what the tests in internal/gatecli assert for each case."
  - "Do the section `A repository with no code` and the sentences on `carry: false` and on a `shared_build` tier with no invocation in internal/gatecli/doc.go, and the list of paths that skip or narrow a tier in docs/dotnet-hub.md, agree with what the code does in a repository with no code, including the cases where a tier passes although its runner would have found tests?"
  - "Does rowLiterals in internal/langtable/literalscan_enforcement_test.go read every row fact that the `Literals` section of pattern/PATTERN-language-table.md says the tier0 scan matches, the runner extensions (Files.RunnerExtensions) included?"
---

The entries name the places where the round's open points sit; they set no severity and state no outcome.
