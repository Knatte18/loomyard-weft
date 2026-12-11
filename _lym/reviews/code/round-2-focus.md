---
round: 2
focus:
  - "Tier files in internal/fabricengine: does every test file the diff adds or changes, including broadsync_test.go and any new spawn_test.go that holds TestSpawnDetachedPush_StartsNoPusherInsideATent, have test functions that all name one tier, and does `lym loom lint-tiers --base 6ee09880622104bda7cfb2b2cbec266ae4425a7f` answer ok? Are that file's header comment and imports consistent with what it holds?"
  - "internal/tenting/tenting.go PolicyFingerprint: when the config directory is a symlink to a directory, or the policy holds a symlink to a directory, does the digest work or fail with a clear error, and not with a bare EISDIR? Does a missing directory still give the empty digest, are relative paths computed so a linked root and a real root give the same digest, and does the doc comment describe how links are handled? Does TestPolicyFingerprint cover the linked-root case?"
  - "internal/dobbyengine/tenterpolicy.go watchTenterPolicy: on the first read on a machine (no digest recorded yet), does the code post, and is that behaviour stated in the function's doc comment and in the tenter policy watch section of internal/dobbyengine/doc.go, with TestWatchTenterPolicy's first-read row matching it?"
  - "Wording of the change notice: in internal/beamcli/dobbyprime.go hubTenterPolicy's ChangeLine, internal/beamcli/doc.go, and the file comment of internal/dobbyengine/tenterpolicy.go, does any text claim that a pull made the change, or that the next launch is sure to be refused, when the watch posts on any content change, including an operator's own approved edit or a revert?"
  - "docs/overview.md: do the internal/dobbyengine/ tree entry (around line 306), the shuttle.tenting paragraph (around lines 756-760) and the prime-only dobby duties in the beam section (around lines 990-991) mention that the prime's dobby watches the hub's _tenter/ policy and tells the orch when its content changes?"
---

Each entry follows one gating or open concern from round 1. Every entry restates its own sites, so the reviewer needs no prior round's output.
