---
round: 3
focus:
  - "D1 and D6 of decision-record.md, plugin tree hash: settle whether every input of the canonical listing (the file mode among them) comes out the same on the signer and on a receiver with another umask, given that the mirror writes permission bits through `info.Mode().Perm()` at tools/deploy/main.go:355."
  - "D1 and D6 of decision-record.md, interrupted install: settle whether an install that dies between the mirror's remove and recreate of the plugin cache version directory (tools/deploy/main.go:316-320), or at any other step, is finished by a later offer, and what decides that a plugin is installed on a machine."
  - "D3 and D6 of decision-record.md, trust state: settle where the pin file and the refused-serial record live and which existing guard keeps a confined session from writing them, checked against tentGuards at internal/shuttleengine/tenterreach.go:82-87 and PATTERN-lym-files' Machine-wide state rule."
  - "D4 and D5 of decision-record.md, a release's lymfarm that fails: settle whether the stated rules are reached when there is no previous binary (internal/farmserve/update.go:484-486), when the start script's probe of the installed release fails while the farm holds a release (internal/gatecli/pair.go:756-767), after a fallback to lymfarm.previous, and after updater.connected deletes the previous binary (internal/farmserve/update.go:365-378)."
  - "D4 of decision-record.md, `lym gate farm start --repin`: settle what bounds it from a tented session while a listener is live (internal/gatecli/farmssh.go:571-578), and what it does to the refused records when it names the key the farm already pins."
  - "D2 and D6 of decision-record.md, static lym on an older userland: settle whether the cgo tree-sitter parse there is recorded as observed with its evidence, or whether a stated guard on the receiver reaches that parse before a new lym replaces the old."
  - "D1 and D6 of decision-record.md, the key-holding machine: settle whether a deploy made with an empty release directory and no connected farm can later be overwritten there by an older release a farm offers."
---
The entries cover the places where the latest round found the design open, so that the fixed text gets a fresh read.
