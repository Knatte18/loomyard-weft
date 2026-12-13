# Card 1 — lymdirs-host-dirs

**Create:**
- `plan:internal/lymdirs#LymHostDirName` -> `const LymHostDirName = "lym-host"`
- `plan:internal/lymdirs#TenterGitDirName` -> `const TenterGitDirName = "tenter-git"`

**Extends:**
- `internal/lymdirs/doc.go`

**Uses:**
- `internal/lymdirs#BrokerRunDirName`

**Intent:**
Name the two per-user state directories D7 adds, in `internal/lymdirs/dirs.go` beside `BrokerRunDirName`.
`LymHostDirName` is the host-private directory under lym's per-user state directory (`standalonestate.UserStateDir`):
it holds one directory per hub, named by `standalonestate.Hash8` of the hub's path, and each holds one private directory per host-git operation, the stage's index copy and the lock git takes beside it.
A tent reads it under the agent policy's `lym-state` `[read]` grant and writes nothing there.
`TenterGitDirName` holds the host-git policy's tenter config directories, one per hub, named the same way.
The tent reads it and writes neither it nor its parent, so no tented session can delete it or plant a link to another approved directory in its place.
Each constant's doc comment says where its directory sits and what it holds, as `BrokerRunDirName`'s does.
`doc.go` gains one sentence for each, after the `BrokerRunDirName` sentence, in the "sits there too" form.
Constants alone add no behaviour, so no test is planned.

**ImpactSummary:** Two new constants and two doc sentences; no existing caller changes.

**Commit:** 1: Name the host-private and host-git policy directories in lymdirs
