# Card 3 — keys-farm-mode

**Create:**
- `plan:lymnet/peerengine#FarmKeysMode` -> `const FarmKeysMode = "keys"`
- `plan:lymnet/farmserve#runKeysMode` -> `func runKeysMode(host Host, args []string) int`
- `plan:lymnet/farmserve#TestFarmKeysPrintsTheKeyLinesForTheFarmUserAlone` -> `func TestFarmKeysPrintsTheKeyLinesForTheFarmUserAlone(t *testing.T)`

**Edit:**
- `lymnet/farmserve#RunMode`
- `lymnet/farmserve#refuseUnknownMode`
- `lymnet/farmserve/doc.go`
- `lymnet/peerengine/doc.go`

**Uses:**
- `plan:lymnet/peerengine#KeyLines`
- `lymnet/farmserve#serveOptions`
- `lymnet/farmserve#entryFlags`
- `lymnet/testkit/farmkit#PolicyFile`
- `lymnet/testkit/farmkit#ProbeFlagsWithPolicy`

**After:**
- `2-policy-public-keys`

**Intent:** D8's keys farm mode, which sshd runs through the root-owned wrapper as `AuthorizedKeysCommand` for the farm user.

`peerengine.FarmKeysMode` is the mode word, declared beside `FarmEntryMode` in `sshwords.go`, since the peer setup script spells it in the wrapper.
`RunMode` dispatches `lym farm keys <user> [flags]` to `runKeysMode`; `refuseUnknownMode` names the form, and `RunMode`'s doc comment describes it.
`runKeysMode` parses the serve mode's flags after the user, as the entry mode does, so `-test-policy` beside `-test-root` points it at a test's policy file, and nothing of the user becomes a flag.
It then:
- refuses to run as root, through `probeNotRoot(os.Geteuid())`, exit 1 with one line on stderr: sshd runs it as `AuthorizedKeysCommandUser`, the farm user, and a run as root means a broken drop-in;
- prints nothing and exits 0 when the user is not `netdirs.FarmUserName`, so the farm user's `lym` decides keys for that account alone;
- reads the policy at `Options.PolicyFile`; a missing file prints nothing and exits 0, an unreadable or malformed one exits 1 naming the file and the way forward, `lym peer start` on this machine, which writes the policy anew;
- prints `peerengine.KeyLines(policy)` and exits 0, or exits 1 with `KeyLines`' refusal, which names `lym peer start`, when a policy peer lacks its key.
sshd treats an exit other than 0 as no keys, so every refusal refuses the login.

Bound: the mode prints key lines for the farm user's account alone, and only the operator's user writes the policy it reads; the farm user's own `lym` could print any line, for its own account alone, which D8 accepts.
It writes nothing and starts no process.

Test, tier1, in `lymnet/farmserve` beside the entry test: `TestFarmKeysPrintsTheKeyLinesForTheFarmUserAlone` runs the test binary's farm role through `farmstart.Run` with `entryFlags`, whose policy file the kit writes through the record, so its peer carries a key.
Rows: the farm user gets exit 0 and exactly one line, naming the kit's peer in its comment (the line's options and key are `KeyLines`' test's to pin); another user name gets no output and exit 0; a policy file written as literal JSON in an earlier build's format, with no `public_key`, handed in through `farmkit.ProbeFlagsWithPolicy`, exits 1 with no output, the exit status sshd reads as no keys (the refusal's wording is `KeyLines`' test's).
The root refusal reuses the start probe's check, whose refusal the farm's start-probe tests hold, so it gets no row.

`farmserve`'s `doc.go` lists the mode among the modes, and `peerengine`'s names `FarmKeysMode` beside the entry's words.

**ImpactSummary:** One new farm mode in RunMode's dispatch and its usage line; no existing mode changes.
