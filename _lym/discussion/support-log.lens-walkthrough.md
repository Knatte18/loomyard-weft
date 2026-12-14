```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end, feeding each step what the step before it actually produces.

**Findings**

1. **BLOCKING** — D4, D5 and the Constraints migration bullet: the first move onto this build leaves the farm with no pin and no stored release, so it can never verify a release.
   Evidence: `internal/gatecli/farmdoc.go` says `lym gate farm start` runs only "while no farm is connected", or when the farm offers fewer slots than configured. Under D4, that start is the only writer of the farm's pin.
   Case:
   - The old-protocol farm on Septim is running.
   - Neve's listener, which holds the release, updates it through the old frames (D5).
   - The farm restarts through its own update path, not through the start script. It now runs the new `lymfarm`, with no pin and no stored release.
   - Neve's later push of the whole release then fails D4's check against the pin.
   - OSL46, deployed by hand and so with an unsigned `lymfarm` whose hash differs, gets no offer and no runs.

   This holds until something restarts the farm over SSH. The migration bullet claims the opposite. Possible fixes: the update frames carry the pin, or the migration names a manual `lym gate farm start` after the first swap.

2. **MEDIUM** — D6 and D7: the record says `internal/selfexec` re-execs long-lived processes after an install, but the farm listener drains when its binary is replaced. It does not re-exec.
   Evidence: `farmdoc.go` says "A replaced binary starts the drain". It also says a gate call "starts the listener unless one is live, draining or not".
   Case on Neve:
   - Deploy replaces `lym` and `lymfarm`, and the live listener begins to drain.
   - D7's start of the listener is then a no-op, because a draining listener counts as live.
   - The release reaches the farm only after the old listener ends and a later gate call starts a new one. D7's purpose, delivery at once, is missed.

   Case on OSL46: the listener installs, drains, and stays gone until the next gate call. D6 should say "drains, and the next gate call's listener reconnects". D7 needs its start to wait out the drain, or to replace the old listener.

3. **MEDIUM** — Acceptance criterion 1, the red-first test: it sets up "one of them holding a verified release", which needs `lymrelease`. That package does not exist on the merge base, so the test cannot fail there for the right reason; it fails to compile.
   The spec requires that the test "reaches the bug through code the merge base already has".
   A case that does reach it: start the farm on build A, then connect one listener whose `lymfarm` is build B, unsigned. The merge base swaps the farm to B; after the fix it stays on A.

4. **MEDIUM** — D1 and D6, plugin mirror step 3: the mirror cannot compute its target from what the release carries.
   Evidence: `tools/deploy` computes `<home>/.claude/plugins/cache/<marketplace>/<plugin>/<version>` from `.claude-plugin/marketplace.json` in the repo checkout. A receiver has no checkout, and D1's manifest names only the hash of the plugin tar.
   Fix: the manifest carries the marketplace name, the plugin name and the version.

5. **MEDIUM** — D4: a start from a machine that holds neither a pin nor a key leaves the farm's pin undefined.
   Case: an unlinked machine paired with Septim runs `lym gate farm start`. The record does not say whether that start leaves the pin, clears it, or writes nothing. If it clears it, the next push from Neve is refused.
   Fix: say that only a start from a linked machine writes the pin, and that a start never clears it.

6. **LOW** — D4 and D6: "the farm's serial" is ambiguous between two values.
   - The serial of the release the farm has stored.
   - The serial of the server binary it is running.

   Case: the farm stores a release and offers it before it swaps. OSL46 installs, reconnects with a build that differs from the farm's running one, and holds a release whose serial equals the stored one. Under "running", OSL46 pushes the same release again. Under "stored", nothing happens and OSL46 waits for the swap.
   The record should also say that the Hello must carry the farm's held serial; today it carries only the build id.

7. **LOW** — D4 "holds a verified release": the manifest can stop matching the installed files.
   Case: someone deploys by hand over an installed release, so the installed binaries no longer match its manifest. That machine's listener still believes it holds a verified release and pushes it. The farm's hash check refuses the push.
   Fix: define "holds" as a manifest whose hashes match the installed files.

**Decisions walked**

| Decision | Case | Purpose met? |
|---|---|---|
| D1 | Neve production deploy with a key | Yes, apart from the plugin target (finding 4) and the stale manifest (finding 7) |
| D2 | Static `lym` built on Neve, run on a machine with an older glibc | Yes, on the build evidence |
| D3 | `trust` on OSL46, and a call from inside a tent | Yes |
| D4 | First migration, and steady state | Migration broken (finding 1); start by an unlinked machine undefined (finding 5); steady state holds |
| D5 | Neve dev build, and OSL46 still on the old `lym` | Yes |
| D6 | OSL46 offered a release, two hubs installing under one lock | Install yes; restart claim wrong (finding 2) |
| D7 | Neve deploys while its listener is live | Not met (finding 2) |
| D8 | Glossary line | Yes |

**Tool calls**

- One grep of `internal/gatecli/farmdoc.go` for start conditions, and of `tools/deploy/main.go` for how the plugin target is built. My context lacked when `lym gate farm start` runs, what a replaced binary does to the listener, and where the plugin target path comes from.
