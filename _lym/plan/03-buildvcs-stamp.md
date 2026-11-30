# Card 3 — buildvcs-stamp

**Create:**
- `plan:internal/buildvcs#stampedRevision` -> `var stampedRevision string`
- `plan:internal/buildvcs#stampedModified` -> `var stampedModified string`
- `plan:internal/buildvcs#StampFlags` -> `func StampFlags(id Identity) []string`
- `plan:internal/buildvcs#TestStampFlags` -> `func TestStampFlags(t *testing.T)`

**Edit:**
- `internal/buildvcs#identityOf` -> `func identityOf(settings []debug.BuildSetting, stamped Identity) Identity`
- `internal/buildvcs#Running`
- `internal/buildvcs#OfFile`
- `internal/buildvcs#TestIdentityOf`

**Extends:**
- `internal/buildvcs/doc.go`

**Intent:**
The farm's tree is a fresh `git init` with no commit, so a `go build` there stamps no revision (D10's evidence); D12 has the runner build the prebuilt `lym` with `-buildvcs=false` and the caller's revision and modified flag linked into a variable `internal/buildvcs` reads when a build carries no vcs settings.

`stampedRevision` and `stampedModified` are package variables only the linker sets, through `-X`.
`StampFlags` returns the go build flags that stamp `id`: `-buildvcs=false` and one `-ldflags=-X <import path>.stampedRevision=<revision> -X <import path>.stampedModified=<true|false>` argument, with the import path from one named constant.
An `id` with an empty revision returns only `-buildvcs=false`.
`identityOf` takes the stamped identity: when the settings hold no `vcs.revision`, it returns `stamped`; a build with vcs settings keeps them, so a local build never reads a stamp.
`Running` passes the identity the two variables hold, `stampedModified == "true"` giving Modified; `OfFile` passes the zero identity, since another binary's linked variables cannot be read from its build info.

`TestIdentityOf` takes the stamp as a column, existing rows passing the zero identity, and gains two rows: no vcs keys with a stamp returns the stamp, and vcs keys beside a stamp keep the vcs keys.
`TestStampFlags` is tier0, in package `buildvcs`, with two rows: a modified identity gives `-buildvcs=false` and the one `-ldflags` argument naming both variables and `true`, and an identity with an empty revision gives `-buildvcs=false` alone.
Together they add under 0.01 s to one tier0 run.
That the stamp reaches a built binary end to end is pinned by card 12's tier1 parity test, which reads the farm-built prebuilt `lym`'s identity.

**ImpactSummary:** `identityOf` gains a parameter and its two callers in the package pass it; `Running` changes only for a build with no vcs settings, which no local build is.
