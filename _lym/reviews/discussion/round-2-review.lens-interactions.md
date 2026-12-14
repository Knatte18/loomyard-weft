```yaml
lens: interactions
outcome: reported
```

Task: interactions lens, checking pairs of decisions in the farm-two-machine-builds decision record against each other.

**Pairs checked**

- D1 × D6, partial install: held. Step 4 writes the release directory before step 5. A machine stopped between them holds no verified release of that serial, so it is offered the release again and installs again.
- D1 × D6, plugin tree hash against the mirror's file modes: broken (F-i3).
- D1 × D7, signing with an empty release directory, then the way forward through `lym gate farm pair`: held. The new listener installs the farm's older release, which fills the release directory, so the next deploy signs above it.
- D1 × D4, serials from the farm's Hello, refused ones included: held.
- D3 × D4, first-listener pin and which key a machine trusts: held for a machine with a key only or a pin only. Broken wording for a machine holding both a key and a pin (F-i4).
- D3 × D4/D6, `trust` and `--repin` clearing refused records: held.
- D4 × D5, old-frames migration followed by storing a release the farm already runs: held. The line about a release the farm already runs covers the swap.
- D4 × D5, failed only release, then a bootstrap that skips refused builds and the way forward of a new deploy: held.
- D4 × D5, restorePrevious bringing back an earlier release: held.
- D4 × D5, the start script's fallback to the previous binary: broken. The record does not state the farm's running and stored release after the fallback (F-i5).
- D4 × D6, the offer rule against the install condition, a receiver's refused serial, and a dev-stamped listener declining: held.
- D5 × D7, a Neve hub on a dev build against the deploy's replacing start: broken (F-i1).
- Scope (out of scope: a machine with neither key nor pin) × D5 and the migration constraint: broken (F-i2).
- D6 × D7, the receiver's drain after an install and the next gate call: held. `startFarmListener` returns nil while the draining listener still matches, so that call runs locally, as D7's bound says.
- D6, the machine-wide lock against skipped steps when two hubs share a machine: held.
- Acceptance criteria × D4/D5/D6/D3/D7: held. The red-first test needs no release code, and the broad test covers pin, push, offer, refusal and repin.
- Constraint `PATTERN-gate-farm` × D6's plugin mirror: held. The mirror lives in `lymrelease`, and the tar travels over `farmwire`.

**Findings**

- **F-i1. MEDIUM, design, `_lym/discussion/decision-record.md#D7`**
  - D7's replacing start ends every live listener whose recorded binary differs from the installed `lym`, a dev-stamped one included. It then starts a production listener for that hub.
  - The dev hub's later gate calls find a matching live listener and start nothing, so they go through the production listener to the farm.
  - That contradicts D5's line that a Neve hub running a dev build keeps its gate runs local.
  - Evidence: decision-record.md D5 lines 174–175, D7 lines 209–215; `internal/gatecli/pair.go:548-551` (a live listener whose address, token and forward match returns nil).

- **F-i2. MEDIUM, design, `_lym/discussion/decision-record.md#Scope`**
  - Scope's out-of-scope list says a machine with neither a key nor a pin "deploys and runs as today, updated by hand".
  - Under D5, such a machine paired with the farm no longer sends its `lymfarm`. Its start script fetches nothing while the farm holds a release, and it cannot install one.
  - A hand deploy on that machine yields other hashes than Neve's release, so its gate runs stay local for good. The migration constraint even requires such a machine to hand-deploy this build.
  - Neither Scope nor D5 states this loss of the farm.
  - Evidence: decision-record.md lines 45, 159–165, 242–246; `internal/farmlisten/update.go:40-47` (today's send on a build mismatch, which D5 removes).

- **F-i3. MEDIUM, design, `_lym/discussion/decision-record.md#D1`**
  - D1's plugin tree hash includes each file's mode, and the receiver computes it over its cache directory after D6 step 2 mirrors the tar.
  - The mirror creates files with `os.OpenFile(dst, …, info.Mode().Perm())`, which the receiver's umask masks.
  - On a receiver whose umask differs from the signer's, the plugin hash never matches. D6's install condition then fires at every offer and mirrors the plugin again each time.
  - That machine never holds a verified release, so it never relays one (D4). The record does not say whether "mode" means the git mode or the mode on disk.
  - Evidence: `tools/deploy/main.go:356`; decision-record.md D1 lines 56–58 and 70–72, D6 line 184.

- **F-i4. LOW, consistency, `_lym/discussion/decision-record.md#D4`**
  - D4 refuses runs to "a listener whose key or pin differs from the farm's". D3 says a machine holding both trusts only its pin.
  - Read literally, a machine whose pin matches the farm's but whose own key differs is refused.
  - D4 should compare the machine's trusted key (D3).
  - Evidence: decision-record.md lines 103–104 and 115.

- **F-i5. LOW, design, `_lym/discussion/decision-record.md#D4`**
  - D4 says the start script's fallback to `lymfarm.previous` leaves the farm holding the earlier release again. Only restorePrevious records the failed build as refused.
  - When the script's probe of the installed release fails for a cause other than the machine, the script runs the previous binary directly. No path then records the installed release refused or restores the stored release to the earlier one.
  - The farm runs the earlier `lymfarm` while it still stores the newer release. Listeners push that release again until a swapped start's probe fails and restorePrevious refuses it.
  - Evidence: `internal/gatecli/pair.go:756-760` (fallback loop) and `:677` (only a failure on the machine stops the script); `internal/farmserve/serve.go:242-250` (restorePrevious only on a swapped start); decision-record.md lines 142–143.

Tool calls:
1. Read `.claude-plugin/marketplace.json`, `copyEntry` in `tools/deploy/main.go`, and searched the plugin for files it builds in its cache: the manifest did not cover how the mirror sets file modes, which D1's plugin tree hash depends on.

I created no throwaway repositories.
