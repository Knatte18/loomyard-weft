# Card 11 — relay-key-line

**Create:**
- `plan:internal/peerengine#SyncLinkLine` -> `func SyncLinkLine(dirs Dirs, peer string) error`
- `plan:internal/peerengine#linkLine` -> `func linkLine(lym, path string, peer Peer) (string, error)`
- `plan:internal/peercli#ownUserOfferNote` -> `func ownUserOfferNote(before peerengine.Record, machine string) string`

**Edit:**
- `internal/peerengine#Dirs`
- `internal/peerengine/doc.go`
- `internal/peercli#productionDirs`
- `internal/peercli#newCommand`
- `internal/peercli#newHarness`
- `internal/peercli#runApprove`
- `internal/peercli#runRevoke`
- `internal/peercli#runServe`
- `internal/peercli#TestPeerVerbs`
- `internal/peercli/doc.go`
- `cmd/lym#excludedModules`
- `docs/gate-farm.md`

**Extends:**
- `pattern/PATTERN-lym-files.md`

**Uses:**
- `internal/peerengine#authorizedKey`
- `internal/fsx#AtomicWriteBytes`

**After:**
- `2-peer-setup-script`
- `10-peer-link-relay`

**Intent:** Have `approve` on a sender authorize an own-user peer's key for the relay, and `revoke` remove it (D5, D1, D2).

`Dirs` gains `AuthorizedKeys`, the operator's own `~/.ssh/authorized_keys`, which `productionDirs` fills from `os.UserHomeDir`.
That follows `HOME`, so a test that runs the built verb sets `HOME` and never reaches the developer's file.
`Dirs` also gains `Path`, the `PATH` of the approving process, which `productionDirs` fills from the environment.
A sshd session runs the forced command with a bare `PATH`, so the line carries this one for the listener the relay starts to read its toolchain on.
An empty `Path` omits the prefix.
The line holds the `PATH` of the peer's last approve, and approving that peer again refreshes it.
`SyncLinkLine`, in `internal/peerengine/linkline.go`, makes that file match the record for one peer:

- A peer the record approves with an offer of own-user mode has one line,
  `restrict,command="PATH=<path> <lym> peer link <peer>" <type> <key> lym-peer-<peer>`.
- A peer of another mode, and a peer the record lacks, has none.

It finds its own line by the closing `lym-peer-<peer>` comment and leaves every other line byte for byte.
The path of `lym` and the `PATH` value are each quoted for the shell sshd runs the command with, and again for the double quotes of the option.
The key goes through `authorizedKey`, so nothing but its type and data comes from the offer.
It works under a lock of its own beside the record and reads the record inside it, so concurrent verbs leave the file matching the last record.
The lock's path derives from `Dirs.RecordPath` with a suffix constant in `internal/peerengine`, as the record lock's does.
`pattern/PATTERN-lym-files.md`'s account of the peers directory gains that lock.
It follows a symbolic link to the real file, writes through `fsx.AtomicWriteBytes` and leaves mode 0600, in a directory of mode 0700 it makes when there is none.
It touches no file when the content already matches.

`runApprove` and `runRevoke` call it after the record has changed.
An approve that replaces an own-user offer with another mode's so drops the line.
A failure is the verb's refusal: it says the record did change, names the file, and its way forward is to fix the cause and run the same command again.
For a revoke that message also says that the relay already refuses the peer, since the forced command reads the record.
A second `revoke` of a peer the record no longer holds would be refused before it reaches the file,
so `runRevoke` removes the line of an unapproved peer first and reports that instead when there was one.

`runServe` with `--own-user` on a machine whose record held another mode, and which has peers, adds `ownUserOfferNote`.
It says that each peer needs a new offer, which names this machine's new mode, and names the two commands for each:
`lym peer offer <peer>` here and `lym peer approve <this machine> --offer <token>` there, whose approval replaces the entry.
It adds that the approval repeats the `--hubs` and `--slots` given there before, since an approval without them drops the hubs and resets the cap.

What the line lets through is the relay verb alone: `restrict` turns off forwarding, pty and `~/.ssh/rc`, and the command replaces what the client asks for.

`TestPeerVerbs` gains one subtest, tier0 and under 0.1 seconds.
The harness's authorized keys file holds a foreign line.
An approve of an own-user offer adds the exact line, with the harness's `Dirs.Path` in it, a second approve with a farm-user offer removes it, a third adds it again and a revoke removes it.
The foreign line stays throughout.
While the peer is approved, `serve on --own-user` must name that peer's fresh offer in its note.
`excludedModules`' reason for `peer` names the operator's authorized keys among what its verbs write.

**ImpactSummary:** `approve` and `revoke` now edit the operator's own authorized keys file, one marked line per own-user peer.
