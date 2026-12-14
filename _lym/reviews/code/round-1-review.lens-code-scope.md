```yaml
lens: code-scope
outcome: reported
```

**Changes and the decision each builds**

| Change | Decision (card) |
|---|---|
| `lymdirs` release, pin, lock and key names; the `lymdirs` and `githubclient` doc sentences; `PATTERN-lym-files` machine-state bullets | D1, D3, D6 (1); docs forced |
| `lymrelease` manifest, signature, tree hash, serial and release directory; overview tree line | D1 (2) |
| Key, pin, trusted-key rule and refused record | D3, D6 (3) |
| Plugin mirror moved out of `tools/deploy`; plugin tar, installed-plugins read and verified-release check; fslink allowlist key and its background text | D1 (4); the rest forced |
| `lym machine release key` and `trust`, with docs and the `PATTERN-cli-cobra` line | D3 (5) |
| `lym quarry probe`, `ProbeGroup` and `ProbeVerb`, the quarry docs and the pattern line | D2, D6 step 1 (6) |
| Hello serial fields, offer, fetch and chunk frames, `UpdateProbeBound` and the `farmserve` alias | D1, D6 (7); wire side of the record's goal |
| `Decide`, `Install` and `RunProbe` | D6 (8) |
| Listener records serials and binary digest, takes offers, sets the release down cause and waits for an install; help text and `greetAs` | D1, D6, D7 (9) |
| `farmcore.ReplaceListener`, `lym gate farm replace-listener` and the listener wiring | D7, D6 (10). Replacing on a config change goes beyond D7's binary identity, but card 10 asks for it |
| `release-refused` hub event, its importance and the digest help text | D6 (10) |
| Static production `lym` build and its test, whose doc comment carries the container command | D2 (11); added entry |
| `tools/deploy` signing, release write, listener starts, package doc and overview | D1, D7 (12) |
| `readMarketplace`, `marketplacePlugin` and `farmBinaryName` refactors | forced by card 12 |
| `tiergate.Require` moved to the first line of the tests; `gatecli/doc.go` trimmed | forced by the tier guard and the file-length cap |

**Decisions and the changes that build them**

| Decision | Built by |
|---|---|
| D1 | Cards 1, 2, 4, 7, 9 and 12 |
| D2 | Cards 6 and 11 |
| D3 | Cards 3 and 5 |
| D6 | Cards 3, 6, 8, 9 and 10. The "does not push" rule for a dev listener is left to the later push path, as card 9 states |
| D7 | Cards 9, 10 and 12 |
| Added after Discussion (container check runs off the run) | Card 11: no container run, and the command and image are in the test's doc comment. The change description it also asks for (`_lym/landing/summary.md`) does not exist yet, so there is nothing to judge |

D4 and D5 are outside this part by the record's goal.

**Findings:** none. Every change traces to a decision or is forced by a traced change, and every decision in this part is built.

**Tool calls:** none; the inherited context was enough.
