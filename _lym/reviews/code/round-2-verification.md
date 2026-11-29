---
round: 2
entries:
  - key: config-key-names-literal-in-beammodes-warnings
    status: closed
    finding: F1
    reason: "f30eda1c7 makes readBeamSetting's warning in internal/hubgeom/beammodes.go log its key attribute as configengine.KeyName(dobbyengine.ConfigSpec().Name, key), with message and error attribute unchanged."
---
