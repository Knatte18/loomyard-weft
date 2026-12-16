---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    location: internal/farmserve/entry_integration_linux_test.go:705
    summary: "TestLackingPackages (six cases of the dpkg status reading) is removed with no Loosened-Check trailer, and the entry's packages row asks for one name list only"
    fix: "Keep the removed cases held by adding rows to the PackagesPrintsTheNamedPackagesTheMachineLacks subtest (or a table test of missingPackages in package farmserve) for: a name only a removed (config-files) package provides is lacking, a name an installed package provides is held, a package of status not-installed is lacking, and a status file with no stanza lacks every name. Take each expected list from the literal stanzas of testdata/dpkg/neve-status (unverified: which of its packages carry Provides and which are config-files; line 55 holds one config-files stanza), never from calling missingPackages. Alternatively add a new commit (git commit --amend is refused) whose message carries a Loosened-Check trailer naming TestLackingPackages and the commit that moves its cases, but only if rows hold the same cases. Unverified that the added rows fail once missingPackages is broken."
    origin: lens:code-affected-set
  - id: F2
    severity: LOW
    class: design
    location: internal/peerengine/record.go#Approve
    summary: "Approve, Revoke and SetServing write the policy file before the setup script is rendered, so a script failure rejects the record update but leaves the policy ahead of the record"
    fix: "In Approve, Revoke and SetServing call writeSetupScript before writePolicy inside the update function (renderSetupScript reads only the next record, which is already built), so a render or write failure leaves the policy untouched; or render the script text first and write both files only once both renders succeed. Unverified: that no test relies on the policy being written first."
    origin: lens:code-correctness
  - id: F3
    severity: LOW
    class: design
    location: internal/farmlisten/forward.go#setForward
    summary: "A failed port ask records Port 0 and erases the last known forward port, so forwardCandidates returns nil and a connecting farm is told the listener's direct addresses, which its dialer bars under the SSH transport"
    fix: "In setForward keep the record's previous Port when the new port argument is 0, so only a successful ask changes the recorded port. Add a row to TestRunKeepsItsForwardSession only if a failed ask after a held session must keep the port; otherwise leave the existing rows."
    origin: lens:code-correctness
  - id: F4
    severity: LOW
    class: design
    location: internal/farmserve/link.go#openLink
    summary: "A session that closes its output with exit 0 and no pairing, and an askHubs answer of {} or ok false with no error text, format a nil error with %w and print %!w(<nil>)"
    fix: "In openLink's io.ErrUnexpectedEOF branch, when cmd.Wait() returns nil replace err by errors.New(\"the session ended before it gave a pairing\") before calling linkFailure; in askHubs' case err == nil, build the error from a fixed text such as errors.New(\"the answer holds no hub list\") when decoded is nil, and keep the %w form only when decoded is non-nil."
    origin: lens:code-correctness
  - id: F5
    severity: LOW
    class: design
    location: internal/peercli/link.go#runLink
    summary: "Two live hubs that share a short name are both listed by the hubs answer, yet hub <shortname> refuses that name, so the runner's loop for it fails on every ask"
    fix: "In the isHubs branch of runLink leave out every shortname that more than one live hub holds (count shortnames over hubs first and list a name only when its count is 1), so hubs lists only names the hub command accepts."
    origin: lens:code-correctness
  - id: F6
    severity: LOW
    class: design
    location: internal/farmserve/dial.go#barsRemote
    summary: "A candidate host name that resolves to loopback is connected to before the connection is closed, so the server still opens a TCP connection to an unpinned loopback port although the entry says it dials no other loopback port"
    fix: "site not found — the default dial of Options.Dial (nil means the network) was not read. Make the default dial a net.Dialer whose Control hook refuses a loopback remote address at any port other than the pinned one, so the connect itself never happens, and keep barsRemote as the check for an injected Dial. Unverified: where the nil Dial default is built in farmserve and whether the test mode with AnyLoopback needs the hook bypassed."
    origin: handler
---

### [MEDIUM] Removed TestLackingPackages with no Loosened-Check trailer

**Location:** internal/farmserve/entry_integration_linux_test.go:705
**Issue:** The change to `internal/gatecli/farm_test.go` deletes `TestLackingPackages`, whose cases pinned a name an installed package provides, a `config-files` status counted as lacking, a `not-installed` status and empty output.
The commit trailers name `TestRenderFarmSetupScript`, `TestSSHPublicKey`, `TestWriteFarmMachineSetup`, `TestFarmPair` and `TestStartScript`, not this test.
The reading moved to `missingPackages` in `farmserve`, whose only test is one integration row against a recording.
That row asks four names and expects one, so it does not pin the `config-files`, `not-installed` or virtual-name states.

### [LOW] Policy file written ahead of the record on a setup-script failure

**Location:** internal/peerengine/record.go#Approve
**Issue:** `writePolicy` runs before `writeSetupScript` inside the `state.UpdateJSON` function.
When the script cannot be rendered or written, the record update is rejected and the policy file already holds the new content.
The farm entry then approves a peer or hub the record lacks, with no port pinned in the record for it.

### [LOW] A failed port ask erases the recorded forward port

**Location:** internal/farmlisten/forward.go#setForward
**Issue:** `forwardRound` returns port 0 when the ask fails, and `setForward` stores it.
`forwardCandidates` reads a port of 0 or less as unknown and returns nil, so a farm that connects meanwhile is told the listener's own addresses.
Under the SSH transport the farm's dialer bars those loopback hosts, so the farm cannot connect until a later round succeeds.

### [LOW] A nil error formatted with %w

**Location:** internal/farmserve/link.go#openLink
**Issue:** `cmd.Wait()` returns nil for an exit 0, and `linkFailure` formats `%w` over that nil.
`askHubs` does the same when the decoded answer carries neither `ok` nor an error text.
Both produce the text `%!w(<nil>)` in the log cause.

### [LOW] hubs lists a short name that hub refuses

**Location:** internal/peercli/link.go#runLink
**Issue:** `hubToLink` refuses a short name that more than one live hub holds, but the `hubs` branch lists each such hub.
The runner starts one dial loop per listed name, and each ask for that name fails.

### [LOW] A host name resolving to loopback is connected before it is barred

**Location:** internal/farmserve/dial.go#barsRemote
**Issue:** `barsRemote` closes the connection after `Dial` has returned, so the TCP handshake with the unpinned loopback port has happened.
D5 says the server dials no loopback port beyond the pinned one, and the test only asserts that no byte reaches the listener.

## Rejected

- AllowStreamLocalForwarding no in the sshd drop-in (code-scope, LOW): a unix-socket forward is a local forward, so the setting serves D5's "a login opens no local forward", and the test pins it.
- A narrowing re-approval adds a Revoked entry for the dropped hub's ports (code-scope, LOW): the applied key line still carries the dropped permitlisten, so the entry is what keeps the permitlisten bound true.
- Tented gate farm start refused unconditionally (code-scope, LOW): the peer key lies in the credential directory that no tent may read, so the start cannot work in a tent; the docs and help text state the refusal.
- The operator's .ssh path literals have no lymdirs name (code-affected-set, LOW): PATTERN-lym-files governs lym's own files, and these are the operator's ssh files.
- passOpened may leak the ssh process on a failed handshake (code-correctness, LOW unverified): farmwire's exchange closes the connection on every failure, and Handshake closes it on the proof and challenge errors.
