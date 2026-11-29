```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of decisions in the record that act on the same state, and each acceptance criterion against the decisions it touches.

**Pairs checked**
- D7 × D8 (git init vs. the runner's stray check): held.
- D7 × D9 (run dir vs. the namespace and redirected env): held. The tmux socket path length under the RAM root is not bounded; see F7.
- D8 × D9 (runner in the namespace, talking over stdin/stdout): held.
- D9 × D10 (no network vs. the file-proxy GOPROXY): held.
- D9 env × D10 shared GOCACHE × the green-record constraint: broken (F1).
- D7 free-space busy × D8 binaries kept by hash × D10 trim: broken (F2).
- D10 trim-when-idle × D11/D12 (a farm the chooser keeps busy): broken (F3).
- D12 medians × D14 no-verdict records: broken (F4).
- D3 listener exit × D11 in-flight leases × D14: broken (F5).
- D14 local rerun × the existing retryTier × D12: unclear (F6).
- D12 local wait "waiters ahead" × local pool polling without order: weak (F8).
- D12 farm holders' medians × D2 multi-caller farm: weak (F9).
- D2 heartbeat × tree upload on the same connection: held, as long as the mux interleaves frames below the 15 s bound.
- D3 × D4 (listener per hub, token per machine): held.
- D5 × D11 (`slots: all` per machine): held.
- D6 × D8 (protocol version covers the server and the shipped runner): held.
- D6 mirrored probe × D9 private netns: held. The probe guards only the server's own root namespace, which is harmless.
- D13 × D8 (nested call inherits the runner's one-slot pool on the farm): held.
- D15 × D12 (WallSec includes transfer, both hosts measured slot to result): held.
- Acceptance criteria D12 and D10 do not cover F3 or F4.
- The other criteria and constraints are consistent with their decisions.

**Findings**

- **F1 — MEDIUM — D9 × D10.** The runner's environment does not include the entries the caller computes, so a farm run can pass from Go's test cache.
  - Evidence: D9 builds the farm env from the farm PATH plus the hub `env` module's and the tier's entries. Today the caller also adds `gateslot.WithTestCacheOff`, the run marker and `LYM_TEST_TIER`, through `runTierCommands`/`gateEnv`, and these do not come from those two sources.
  - D10 shares one GOCACHE across every run. Without the test-cache-off entry, a farm run can report a test result Go cached from an earlier run, which is a false green.
  - D9 needs to state that the caller sends its full computed tier env minus the session base. The D9 criterion should check that the test cache is off.

- **F2 — MEDIUM — D7 × D8 × D10.** The RAM root fills with things nothing trims.
  - D8 keeps each shipped `lym` binary and each prebuilt `lym` by content hash. Neve rebuilds `lym` often, so new hashes keep arriving. D9 adds logs.
  - D10 trims only GOCACHE.
  - D7's `--min-free-mb` check then answers busy, so the farm ends up always busy and silently idle.
  - Kept binaries and logs need a bound too, for example LRU or keeping only the last N hashes.

- **F3 — MEDIUM — D10 × D11/D12.** The trim may never run.
  - It runs only "when no run holds a slot". The chooser breaks ties toward the farm, and two slots are often both held under load, so the farm may never be idle.
  - The cache then grows past `--cache-max-mb` until D7 answers busy.
  - The trim needs a path that runs while runs are active, or a point where the farm stops granting until the trim has run.

- **F4 — MEDIUM — D12 × D14.** Cut attempts skew the farm's median downward.
  - D14 writes a no-verdict record with the host, and its WallSec is short because the run was cut.
  - D12's median reads records "that ran (not carried or abandoned)", which does not exclude no-verdict records.
  - D12 should exclude the no-verdict outcome, and the D12 criterion should cover it.

- **F5 — MEDIUM — D3 × D8/D14.** A listener exit cuts every farm run in flight.
  - The listener exits when its binary is replaced, which happens on every lym rebuild on Neve, or when its key is turned off.
  - Every farm run in flight then loses its stream and costs a no-verdict plus a local rerun.
  - The farm stays disconnected until the next gate call restarts the listener and the farm's backoff of up to 30 s expires.
  - The record leaves this out. The listener should drain its leases before exiting, or the record should state the cost as a bound.

- **F6 — LOW — D14 × retryTier.** A farm attempt that does return a result but reports a runner crash or shortage is not covered.
  - The existing `retryTier` reruns that once, but the record does not say on which host. The chooser could pick the farm again.
  - It also does not say whether the D14 rerun and retryTier's rerun count toward one cap or two.

- **F7 — LOW — D7/D9.** The tmux socket path limit is not addressed.
  - TMPDIR sits under `/dev/shm/lym-farm/<run>/...`, and tier2 tmux sockets are limited to about 108 bytes of path.
  - The study warned about this ("keep its path short").

- **F8 — LOW — D12.** "Waiters ahead of the call" has no local meaning.
  - The local pool polls with no FIFO order, and nothing counts its tickets, as exploration found.
  - The local simulation needs a defined stand-in, such as counting live Wait records.

- **F9 — LOW — D12 × D2.** The farm's queue report may name holders whose tier medians the caller lacks.
  - This happens once a second caller or hub dials the same farm.
  - The report should carry each holder's expected end or remaining time, not only its tier.

**Tool calls made:** none.
