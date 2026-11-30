---
round: 2
focus:
  - "internal/yamlengine/set.go, scalarSetTag: for each leaf tag (!!int, !!float, !!bool, !!str, !!null) and each kind of value a set can carry (fraction, exponent, negative fraction, text, YAML 1.1 boolean spelling such as yes or off), does the write land or get refused, and does a typed loader such as dobbyengine.LoadConfig read what was written? Check that the change description's claim about values no key takes matches that behaviour."
  - "internal/yamlengine/set.go, SetValues: the leaf's tag can come from the existing file through applyExistingOverrides in internal/yamlengine/reconcile.go. After a set writes text on a boolean key (beam autonomy=unattended), can a later --set of true or false land as a boolean on a standalone or seed-only base, and does checkTaskSetting in internal/dobbyengine/config.go accept it? Check the same sequence for other leaf types and for per-name entry leaves through setPerNameEntryLeaf."
  - "internal/yamlengine/set_test.go: which rows drive SetValues' branch that changes a non-null leaf's tag and resets its style, and which rows pin that a mistyped value is still refused on the write path?"
  - "internal/yamlengine/set.go, internal/yamlengine/layers.go and internal/yamlengine/doc.go: do the doc sentences on which tag a set writes under, the per-name P.<name>.<rest> ones included, match what the code does?"
---
