---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: "lens:code-affected-set"
    location: docs/research/farm-new-cpu-gate-times.md:8
    summary: "The diff carries out next step 5 of the study farm-new-cpu-gate-times but updates neither its preamble nor its index entry, which PATTERN-research-preamble requires in the same change."
    fix: "Edit two places and nothing else in either file. (1) In docs/research/farm-new-cpu-gate-times.md, change the preamble's folded `outcome` value to say: open; the hub view's two restart tests now hold their port across a restart (step 5); WSL on Septim now has all 32 threads and a file-watch limit of 512, up from 128, and nothing has yet acted on the other next steps. Keep `status: open`, since next steps 1 to 3 remain. (2) In docs/research/README.md, give the `Outcome:` line of the farm-new-cpu-gate-times entry (line 302) the same text, still opening with the word open. Leave the body of the report as it is, next step 5 included."
---

The code does what the board entry asks for, and I found no defect in it.
The one finding is a document the repository's rules require in the same change.

### [BLOCKING] The study this change acts on still reads as not acted on

**Location:** `docs/research/farm-new-cpu-gate-times.md:8`, and `docs/research/README.md:302`

**Issue:** `PATTERN-research-preamble` says that a change that acts on a study "updates the report's preamble and its index entry in the same change".
Next step 5 of this study (line 338) is "Look at the port that `TestRun/DevServeKeepsItsOwnPortAndTheDevMarks` frees and binds again, since that test failed in a lone gate."
Commit `46e22be33` does that, and the board entry's account of the failure matches the study's own (lines 265 to 268).
The diff touches only `internal/hubview/run.go` and `internal/hubview/run_test.go`,
so both outcomes still end with "nothing has yet acted on the figures measured there".
The pattern's test cannot catch it: its background says the check "cannot tell whether a status is still true".
The severity follows from the rule that every violation of a listed constraint is BLOCKING.

## Focus entries

1. **The hold covers every interval the tests assert on.**
   Each first server binds through port 0, so its port is held from the moment the kernel gives it until the test's cleanup.
   The test does pick, close and leave free `plainPort`, but the dev server excludes that port and never binds it.
   The assertions on it read the state record only, so another process may take it without effect.
2. **The restart tests still prove what they proved.**
   A next server that asks for another port gets another port, and the port assertion fails.
   If the earlier server never closed its listener, `heldPorts.Listen` refuses the port as `net.Listen` would, the server falls back, and the same assertion fails.
   I established this by reading, and did not break the code to see it fail.
   One difference from a real close remains: a connection made between the servers would queue instead of being refused.
   No test makes one.
3. **`heldPorts` and `heldListener` are sound.**
   `Close` stores `closed` before it sets the deadline, so an `Accept` it wakes always returns `net.ErrClosed`.
   `Run` waits for `Serve` to return, so no late `Close` reaches the next server's deadline, and the map is never used by two servers at once.
   The cleanup is registered before `startRun`'s and therefore runs after it.
   The comments match the code.
4. **Every listener goes through `Options.Listen`.**
   Both calls in `listenLoopback` use it, the `*net.TCPAddr` requirement is stated on the field, and `heldListener` meets it.
   `serveOptions` in `internal/viewcli/cli.go` leaves the field nil, which gives `net.Listen` as before.
5. **The commit message and its `Root-Cause:` line agree with the diff and with the board entry.**

`lym gate test ./internal/hubview -- -run 'TestRun$' -count=20 -race` gave 120 passed and 0 failed at `tier0`.
That run shows the tests are stable now; it does not reproduce the original failure.

## Rejected

- `lens:code-scope`, LOW: the change to `FailedReexecEndsTheServerAndAKeptIdentityServesAgain` is unrequested scope.
  That test has the same defect in the same file, the edit loosens nothing, and a revert would leave the failure the task is about in the sibling test.
- `handler`: the refusal text `heldPorts.Listen` writes by hand breaks `PATTERN-test-stand-ins`.
  `listenLoopback` reads only whether that error is nil, and the pattern exempts a value the code under test never interprets.
  The sockets themselves are real.
