---
round: 1
entries:
  - key: seed-child-removes-local-overrides
    status: open
    finding: F1
    reason: "af16063fa limits removal to recorded modules, but writeRunSettings in seamchild.go still calls WriteLocalOverride for every module the settings name, overwriting a local file Seed-Child never wrote (F1 option a asks remove or overwrite only its own), and no `lym config --layer local --set` refusal (option b) was added."
---
