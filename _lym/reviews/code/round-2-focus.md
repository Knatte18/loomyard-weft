---
round: 2
focus:
  - "In internal/gateslot/reinterpret.go, AddCommentsLintToBurlerFix, and its test TestAddCommentsLintToBurlerFix in internal/gateslot/reinterpret_test.go (diff from 5ff455a1b3d3d984ed9565810db05584183921f1): does every config key named in a returned message follow PATTERN-config-key-names, in full as module plus dotted path, rendered through the key-name helper from named constants, and does the test assert the text the helper renders?"
  - "In the same function: what happens to the hub gate.yaml when the code-burler-fix entry or its lints value is a YAML alias, an anchored list that another gate key aliases, null, or an empty list? Settle whether each shape gives a correct file and a truthful returned line, and whether the doc comment and tests match the behaviour."
---
