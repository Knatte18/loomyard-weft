---
round: 2
entries:
  - key: tier0-move-and-rig-sharing-not-made
    status: closed
    finding: F1
    reason: "cdba76bd7 runs the scripted crash, shortage and budget re-run rows in TestFallbacksOverAScriptedFarm with no farm, keeping one live crash and one live re-run row; the named live-hub steps each assert a live effect, so none had to move, and summary.md names what each test shows."
---
