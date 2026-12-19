# Measure a cold restore's upload per language with machine restore-bytes

`lym machine restore-bytes --language <row> <dir>` runs a language's dependency restore in a fresh checkout,
with an empty agent cache, inside a tent of its own.
It reports the bytes the restore sent to each host, the shipped agent policy's `session_bytes` budget,
and each budget the restore passed.
It needs no operator step: it reads no hub's tenter config, writes none and asks for no approval.
`docs/benchmarks/cold-restore-bytes.md` holds the first measurements of the `lyt`, `cs` and `sbone` hubs' languages,
with a proposed `session_bytes` for each language.

## What changes

- **Language table.** A row's tent block gains `restore`, the argument list that fetches a project's dependencies:
  `[go, mod, download]`, `[dotnet, restore, -m:1]` and `[npm, ci, --ignore-scripts]`.
  The other rows name none, and the verb refuses them, naming the rows that have one.
  `docs/languages.md` describes the key.
- **`internal/restorebytes`** (new) runs the measurement.
  It runs tenter's proxy in-process from tenter's Go package on an ephemeral loopback port, in log mode,
  with the shipped policy's untrusted ports, hosts and session, host and new-host budgets.
  The daily budget is left out, so a measurement spends nothing of the day's budget the agents share.
  The restore gets the policy's environment pointed at that proxy and the row's tent settings,
  with the agent cache and temp directory placed in the measurement's own directory.
  The proxy's events are summed per host.
- **`internal/machinecli`** adds the verb and its hidden stage, `lym machine restore-bytes-stage`.
  The stage is the same binary started again.
  It confines itself through tenter's Landlock restriction, then runs the restore.
  The restore may read and execute every path, write only the checkout, the measurement's directory and `/dev/null`,
  and connect over TCP to the proxy's port alone, so every TCP byte it sends is counted.
- **`internal/tenting`** exports `RowTentSettings`, which resolves a row's tent settings into any cache directory,
  and `ShippedAgentPolicy`, the embedded agent policy parsed as tenter parses a grants file.
  The hub's own tent settings now go through `RowTentSettings` with the hub's agent cache root, unchanged in effect.

## Results

Every restore measured sends well under the shipped 1 048 576 bytes, and none passed a budget.
The largest cold restores: TypeScript 60 913 bytes, C# 20 511, Go 163 239 (lym's own `go.mod`).
`lym-sandbox-onerepo` declares no module and sends nothing.
The report proposes 262 144 for TypeScript, 131 072 for C# and 1 048 576 for Go:
four times each language's largest measured restore, rounded up to a power of two,
since the budget also bounds a session's other uploads, which were not measured.

## Design decisions

- **A tent of its own instead of `tenter run`.** `tenter run` starts only from an approved config directory,
  and approval needs the operator's terminal.
  The measurement composes the proxy and the Landlock restriction from tenter's Go package instead,
  so it needs no approval and leaves every agent's tent as it is: no hub's `_tenter/` is read or written,
  and the approval store is untouched.
  The stage runs without namespaces, so it has no private `/tmp`; the TCP fence still holds without them.
- **dotnet restores in one node.** MSBuild places its worker nodes' sockets in `/tmp` whatever `TMPDIR` says.
  A multi-node restore hung in the stage, and passed once the host's `/tmp` was writable.
  Rather than let a measured restore write, and connect to sockets in, the host's `/tmp`, the row restores with `-m:1`.
  NuGet's download runs in the solution's one restore task in either mode, so the node count does not change its tunnels.
- **Two homes.** The report measures the real home, as an agent's start on the machine sees it,
  and an empty `HOME`, which bounds a machine with no user package caches:
  the dotnet row's `NUGET_FALLBACK_PACKAGES` and the policy's `GOPROXY` reach caches under the home.
  For the empty home, dotnet's one-time NuGet migration ran unconfined first, since it takes a named mutex under the host's `/tmp`;
  the migration fetches no package.
- **An extra Go project.** `lym-sandbox-onerepo` has no dependencies, so lym's own `go.mod` stands as the Go figure.
- **New tests.** `TestRestoreBytes_MeasuresAConfinedRestore` in `internal/machinecli` is the first test of the verb:
  a tier1 flow through a built lym, covering a restore with nothing to fetch, a row with no restore,
  and the stage's TCP fence, which admits the proxy's port and refuses another.
  `TestSummarizeEvents_SumsTunnelsPerHost` is the new package's table of event summaries.

## To check by hand

- The figures are one run each on one machine (`neve`); the report names its tool versions.
- Re-running the verb on another machine, or with a project whose lock changed, gives that project's figures:
  see the report's `## Reproducing` section.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
