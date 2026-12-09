---
round: 2
focus:
  - "internal/heddleengine/store.go appendUnknown and Condition.MarshalJSON: does a condition whose known part encodes as an empty object and whose only members are unknown keys marshal to valid JSON that keeps each key, and does a save-and-reload round trip in TestStore pin it?"
  - "internal/areaengine/grants.yaml: does a hub run in an area get a read grant on the operator's heddle.json in the lym config directory, and does any test over the default grant list agree with the grant rows?"
  - "internal/heddleengine/replayer.go entryFields row for when: does a test in TestReplayer pin how an entry's condition merges when only one side sets it?"
  - "internal/heddlecli/verbs.go layerWarnings and Store.Set in internal/heddleengine/store.go: do list and get warn when the operator directory does not resolve, and does a glob-only Set keep a condition's unknown keys?"
---
