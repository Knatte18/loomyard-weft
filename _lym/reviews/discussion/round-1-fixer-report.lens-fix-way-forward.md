```yaml
lens: fix-way-forward
outcome: reported
```

Lens fix-way-forward: check that each refusal, next step, row or test the fix added can be carried out from the state it names and leads to progress.

1. MEDIUM — D7 Bound ("the new pairing's snippet carries the new handshake version, and its next start replaces an installed server whose `--probe` prints another"), read with the new D2 lock and handoff sentences.
   - Summary: the frozen-frame way forward is a dead end while the old server is still running.
   - Evidence: under D2, the new pairing's snippet fetches the new binary, renames it into place and execs it. The new server then finds the lock held by the running old server ("hands its pairing to the running server over a root-only unix socket … and exits").
   - The old server, still on the old handshake, takes the pairing and keeps running. The farm stays down until WSL2 restarts.
   - Also, the handoff socket's message format is not among the frozen frames, so a handoff across handshake versions has no stated contract.

2. MEDIUM — D9's new start probes (swap, `WSLInterop`, drive mount, interop socket), D7's `--probe` ("runs every start probe of D9") and D2's snippet ("an answer that fails either check is deleted … tries the next candidate").
   - Summary: on a Septim set up wrongly, the refusal's cause reaches nobody, and the snippet keeps fetching binaries that cannot pass.
   - Evidence: the server never connects, so `lym gate status` ("shows a down farm's reason") has nothing to show. The cause line goes only to the shortcut's WSL window, and nothing says that window stays open.
   - The snippet takes an environment failure for a bad binary: it falls back to the previous binary, then fetches and deletes a fresh binary from every candidate on every start.
   - D19 tells the operator the server refuses, but not where the cause appears.

3. MEDIUM — the D2 `tier1` criteria (snippet fetch, checks, probe, the second start's handoff) against the non-root mode in Constraints.
   - Summary: the snippet rows cannot run at `tier1` as written.
   - Evidence: the snippet is "a fixed bash snippet" run as `wsl -d Ubuntu -u root --`. It writes into the install directory, which the new D11 makes root-only `/var/lib/lym-farm` (mode 0700), and it hands over through a root-only socket there.
   - The non-root mode lets only the server keep "its RAM root, install directory and probe paths in directories the test names". Nothing gives the snippet a test install directory, so a non-root test cannot run it.

4. LOW — D13's new Bound ("the farm's queue report carries the hold; a held call moves local under D15 once the local finish is earlier").
   - Summary: D15 has no term for a hold, so the chooser cannot see one.
   - Evidence: D15's farm wait is "the farm's queue report, which gives each holder's start and the expected run time its caller sent". Nothing adds the hold's length to the farm's expected wait.
   - So a held call's estimated farm finish does not grow, and the move under D15's 10 % margin may never fire.

Tool calls:
- Read `internal/configcli/configcli.go:650-700` and grepped for `config gate --set`, to check that D2's way forward `lym config gate --set farm.enabled=true` uses a module-relative key form the CLI takes. It does: an example in the code is `lym config gate --set tiers.tier0.env...`. My context did not show the flag's key form.
