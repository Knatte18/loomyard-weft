---
round: 2
focus:
  - "internal/dotnetimpact (source.go, lex.go, filter.go): can a test class that dotnet test would select under a filter still be judged a definite no? Settle it for renamed tests and fixtures (TestName, DisplayName, TestMethod with a string), partial class parts, base classes outside the scan or sharing the class's simple name, trait attribute types and NUnit Property categories, and categories under #if/#else."
  - "internal/dotnetimpact, the same files: do the rules that keep a class on an unsettled verdict keep so much that a filtered tier selecting none of the classes is no longer skipped in the ordinary case, such as a class whose base list starts with an interface outside the scan? Do the package doc.go and _lym/landing/summary.md state the bound the code has?"
  - "internal/gatecli/dotnetscope.go shareUnderTierFilter and internal/gateslot: does a tier that still runs get the class terms the board entry licenses, and do docs/dotnet-hub.md, internal/gatecli/doc.go, the doc comments and _lym/landing/summary.md describe that behaviour, including a call's own --filter and the {filter} placeholder?"
  - "internal/dotnetimpact/filter_test.go and internal/gatecli/scopes_integration_test.go: would a test fail if an open class name were lost, if the tier's filter were read in place of the call's own --filter, or if the shared-type rule were applied after the tier filter?"
---
