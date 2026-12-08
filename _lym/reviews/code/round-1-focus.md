---
round: 1
focus:
  - "internal/dotnetimpact/filter.go: can TermsUnderFilter drop a class that dotnet test would run under the same filter? Settle operator precedence, grouping, escapes, the =, !=, ~ and !~ operators, case sensitivity, bare-value filters, unknown properties and unparsable input."
  - "internal/dotnetimpact/source.go: can the source scan miss a test method or category that VSTest sees? Consider inherited, partial, nested and generic classes, assembly or base-class categories, constant or custom trait attributes, display names, parameterized names, conditional compilation, comments and strings."
  - "internal/gatecli (dotnetscope.go, scope.go, tiers.go): does each tier's own filter combine with the call's --filter as the real test command combines them, and does skipping apply only to diff_only and low-risk narrowing?"
  - "internal/gatecli: what does a skipped tier leave behind? Check the shared build, gate verdict, records, counters, coverage and output against what later steps and callers read, including the case where every tier is skipped."
  - "Do the existing callers of the source scan and narrowing changed in narrow.go and source.go keep their earlier behaviour?"
  - "Do docs/dotnet-hub.md, the package docs, internal/gateslot/template.yaml and _lym/landing/summary.md describe what the code does, including its Merge danger call?"
---

The record is a decision record alone, so the board entry under `## Goal` is the measuring stick.
The main risk is a tier skipped although it holds a selected test, which lets a change land untested.
