```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. This covers what the diff's changes force outside the lines it touches.

**List: change, the set found, covered or not**

| Change | Set | Covered |
|---|---|---|
| Listener's SSH forward (`farmlisten/forward.go`) and pinned ports removed | callers, `gatecli`, `docs/gate-farm.md`, `docs/overview.md`, `PATTERN-gate-farm.md` | yes |
| | `PATTERN-daemon-wakeups.md` | **no (1)** |
| | `PATTERN-lym-files.md` (forwards directory) | **no (2)** |
| | sshd drop-in | **no (4)** |
| Server handoff socket and its wait removed | code, `lymdirs` names | yes |
| | `PATTERN-daemon-wakeups.md` | **no (1)** |
| | two test-kit docstrings | **no (5)** |
| Per-hub sender loops of the own-user server removed | code, docs | yes |
| | `PATTERN-daemon-wakeups.md` | **no (1)** |
| New waits: `keepFarms`, the farm request sender, both farm sockets' accept loops | `PATTERN-network-module.md` | yes |
| | `PATTERN-daemon-wakeups.md` | **no (1)** |
| Pairings no longer stored | server start removes them; `FarmPairingsDirName` docs; the test at `farmpeerlink_integration_linux_test.go:486` | yes |
| | `PATTERN-lym-files.md`, `PATTERN-sole-parsers.md` | **no (2, 3)** |
| `farmwire.DecodePairing` and the `Pairing` fields | `farmsocket.go:234`, `pairing_test.go` | yes |
| `gate.farm.listen` and `gate.farm.transport` decide nothing | template, `gateslot/doc.go`, `config.go`, `keynames.go`, `configreg_test.go`, `docs/overview.md:1266` | yes |
| | dated reports under `docs/research` | records of past runs, rightly untouched |
| Bars, drains, `SSHOnly`, `OverSSH`, claims and candidates removed from Go | my search found no Go code naming them | yes |
| | comments that still say a farm "dials" | **no (6)** |
| Swap rule and `MemorySwapMax=0` | `docs/gate-farm.md:564-572, 616, 970, 988`; `farmserve/doc.go:41, 55`; `modes.go:148`; probe tests | yes |
| `BootIDFile` | `setup.go:373` still uses it | yes |
| Declared `PATTERN-gate-farm` change | the `PATTERN.md` line carries the declared text | yes |

**Findings**

1. **MEDIUM, `consistency`: `pattern/PATTERN-daemon-wakeups.md:188-201`**
   - **Summary:** the background file's list of daemon waits still describes three removed loops and names none of the new ones. The diff does not touch this file.
   - **Stale entries:**
     - Lines 188-193 describe the SSH forward in `lymnet/farmlisten/forward.go`, including "each round first asks the farm machine for its pinned port".
     - Lines 194-197 describe the handoff in `lymnet/farmserve/handoff.go`.
     - Lines 198-201 describe the per-hub sender loops in `lymnet/farmserve/link.go`, with one ssh per ask.
   - **Missing entries:**
     - the retry loop in `lymnet/peerservice/farmkeep.go` (`keepFarms`, one second doubling to 30 seconds, plus wake signals)
     - the farm server's accept loop in `lymnet/farmserve/farmsocket.go`
   - **Fix:** remove the three entries and add the new loops.
   - **For the handler:** I read only lines 172-215. If the rule itself requires every daemon loop to be listed, this breaks a listed PATTERN constraint and is BLOCKING. Whether `farmserve/link.go` still exists is also unchecked; I rely on the removal of the relay session per hub.

2. **MEDIUM, `consistency`: `pattern/PATTERN-lym-files.md:148-151`**
   - **Summary:** the file still describes on-disk state that no code writes any more.
   - **Evidence:**
     - Line 148 names `netdirs.PeerForwardsDirName`, which no Go file defines; the pattern file is its only hit in the tree.
     - Line 151 says the own-user server's directory "also holds the stored pairings with their tokens". A server start now deletes that directory (`lymnet/farmserve/prune.go:21`).
   - **Fix:** drop the forwards sentence, and cut the stored pairings from line 151 while keeping the caches.

3. **LOW, `consistency`: `pattern/PATTERN-sole-parsers.md:23`**
   - **Summary:** it reads "The farm server's stored pairing: `lymnet/farmwire`, through `DecodePairing`", but nothing is stored now. `DecodePairing` reads the pairing sent over the farm server's socket (`lymnet/farmserve/farmsocket.go:234`).
   - **Fix:** say it is the pairing a farm connection opens with.

4. **LOW, `consistency`: `lymnet/peerengine/setup.go:187`**
   - **Summary:** the sshd drop-in still sets `AllowTcpForwarding remote`, whose only lym use, the reverse forward, is gone.
   - **Evidence:** key lines are now `restrict,command=…` with no forward allowed, and `docs/gate-farm.md:292` says "The key line allows no port forwarding". No peer key can use the setting, so this is a leftover and not a hole. `_lym/landing/summary.md` discloses that it stays.
   - **Fix:** either set `no`, or keep it with a stated reason. The setting stands above the `Match` block, so `no` would also stop the operator's own `ssh -R` on that machine and would change the root script.

5. **NIT, `consistency`: `lymnet/testkit/farmstart/install.go:27` and `internal/testkit/lymbin/lymbin.go:264`**
   - **Summary:** both docstrings justify the short directory by "the server's handoff socket in it", a socket that no longer exists.
   - **Fix:** drop the sentence, or name the socket that still needs a short path, if there is one.

6. **NIT, `consistency`: `lymnet/farmcore/route.go:104, 109`, `internal/beamsetting/beamsetting.go:139`, `internal/gatecli/farmchoice_test.go:1`**
   - **Summary:** these comments still say a peer is "expected to dial" or speak of a "dial wait". Farms no longer dial the listener; the peer services connect them.
   - **Fix:** say "expected to connect", as `farmlisten/doc.go:17` does.

Commit messages: I found no text there that these changes leave wrong. If finding 1 or 2 is fixed by editing a pattern file, no `Pattern-Departure:` trailer is needed, since the rules themselves do not change.

**Tool calls (6)**
1. Tree search for text about the removed paths, because the earlier search output was only partly seen. It failed on the pathspec.
2. Search for listen, transport, forwarding and swap text. The search failed on the pathspec, but the call did print `PATTERN-lym-files.md:135-165`, which I held only as two short excerpts.
3. Call 1 again with a valid pathspec.
4. Call 2's search again with a valid pathspec.
5. The surroundings of the hits: `PATTERN-daemon-wakeups.md`, `PATTERN-sole-parsers.md`, the test-kit docstrings, the `DecodePairing` callers and the `setup.go` drop-in. My context lacked these texts.
6. A search of docs, stencils and comments for dialing, forwarding and firewall wording, to find members of the set the diff does not touch.

I created no throwaway repository.
