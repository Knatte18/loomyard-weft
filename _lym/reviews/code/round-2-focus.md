---
round: 2
focus:
  - "Trace a deploy under beam.gate_host: farm from the listener drain in tools/deploy/main.go, through the release gate call (ensureFarmListener in internal/gatecli/run.go, startPendingListener in internal/gatecli/farmchoice.go), to writeRelease and replace-listener (ReplaceListener in lymnet/farmcore/listener.go, decideListenerReplace in internal/gatecli/farm.go). Does the signed release reach every held farm, and does the listener record's awaits-own-release mark clear afterwards, given that update and report in lymnet/farmlisten run only on a farm's Hello?"
  - "If a live listener is ended and restarted on this path, what happens to active runs, to farms of every peer the record holds, and to a second deploy or gate call running at the same time? Do the tests in lymnet/farmcore/listener_test.go cover each branch of the decision?"
  - "In lymnet/farmlisten/update.go (report and markBuildDown) and the leaser's Farm method, can a farm carry AwaitsOwnRelease beside a pin or refusal cause, contrary to the field's doc in state.go, and does any reader of the record route on it?"
  - "Do the messages, doc comments and shipped config comments that describe the farm host agree with the code that lets a release gate call run on this machine (internal/gatecli/farmchoice.go, internal/beamsetting/beamsetting.go, internal/dobbyengine/template.yaml), and do messages naming a config key follow PATTERN-config-key-names?"
  - "Does _lym/landing/summary.md match the diff, both in how it says the signed release is pushed and in its Merge danger door, given that the listener state record gains the awaits_own_release key?"
---
