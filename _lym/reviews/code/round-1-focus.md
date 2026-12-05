---
round: 1
focus:
  - "internal/langtable/langtable.go `kindNamed`: it now matches `kind.String()` against the spelled name. Settle whether every kind type's `String` returns exactly the name in its `*KindNames` slice, including the `none` kinds and any kind whose `String` falls back to a formatted value, so the parse accepts and refuses the same names as the index lookup it replaced."
  - "`kindNamed` refusal text: settle whether the `want one of` list and its order are unchanged for each of the six concerns, and whether a kind list that `kindsOf` builds can hold an entry whose `String` is empty or out of range."
  - "cmd/lym/testonlycode_linux_test.go allowlist: settle whether each removed entry (`ScopeKinds`, `RedFirstKinds`, `ExtrasKinds`, `BuildCacheKinds`, `kindsOf`) is now reached from a main through the parser, and whether any other allowlist entry or production function the change touches is left stale or newly unreached."
  - "Scope against the answer key: the record asks only that the dead-code guard pass again. Settle whether rewriting the six doc comments and the `kindNamed` signature is licensed by that goal, and whether the commit's `Root-Cause:` trailer names the defect the diff removes."
  - "Change description `## Merge danger`: settle whether `two-way` and the one-word blast radius `langtable` fit a change to parsing code that the farm and gate packages read, and whether any claim in the description is not borne out by the diff."
---

Seed focus from reading the decision record, the diff and the change description.
