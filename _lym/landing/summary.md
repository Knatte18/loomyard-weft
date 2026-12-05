# Research: probe the area's network exit and per-session folders on Neve

Adds `docs/research/platform/area-access-probes-2026-12.md` and its probes under `docs/research/platform/area-access-probes/`.
The study tries the mechanisms that the closed area's planned network exit and per-session folders rest on, before either is designed.
The planned exit is a Landlock TCP port rule, a seccomp filter refusing UDP and raw sockets, and one logging CONNECT proxy.
The per-session folders are a Landlock domain nested inside the hub's.
The report is listed in `docs/research/README.md` under platform with status `open`.

## What the probes are

Each program carries `//go:build ignore`, so no package build or vet sees it.
`run.sh` builds them from the repository root and runs each three times in its own empty directory under a work folder given as its argument.
- `confine` sets `no_new_privs`, then applies a Landlock connect rule allowing one TCP port, the UDP and raw socket filter, or Landlock folder grants, and runs a command in its place.
- `netprobe` tries TCP, Multipath TCP and UDP connects with no ruleset, under a rule allowing a loopback port, and under a rule allowing 443.
- `proxyprobe` runs a minimal CONNECT proxy outside every ruleset. It runs `curl`, `git ls-remote` over HTTPS, `go mod download` and resolver commands under the restrictions, and times 20 direct and 20 proxied runs of each program.
- `folders.sh` nests `confine -allow-dir` domains over a hub folder holding two worktree folders.

The raw output of all twelve runs is committed under `data/`, with the work folder's path written as `<work>`.

## Findings

- The port rule holds for plain TCP on 127.0.0.1, ::1 and a remote host, and refuses every other port with `EACCES`.
  A socket made with `IPPROTO_MPTCP` connects to ports the rule does not allow, on loopback and remote alike, in all three runs.
  Neither the area's current filter nor the proposed one refuses such a socket.
- The UDP filter breaks every name lookup over UDP and ICMP ping, so it breaks every program that resolves a name.
  Given the proxy in their environment, curl, git and `go mod download` all work under the filter and the port rule.
  DNS over TCP works under the filter alone and is closed by the port rule.
- The proxy sees `host:port` per connection, one for curl and git and five for `go mod download`.
  On loopback it adds 44 to 110 µs per connection.
  With the real programs, the network's spread hides that cost: their medians moved by −62 to +29 ms.
- From Claude Code's documentation, not tested: WebSearch runs on Anthropic's side, and where WebFetch fetches is not stated.
  Claude Code honors `HTTPS_PROXY` but not SOCKS, and a PreToolUse hook receives WebSearch's `query` and WebFetch's `url`.
- A process inside a hub-wide domain can nest a domain on its own worktree.
  It then cannot read or write a sibling worktree or list the hub root, and its children inherit that.
  The hub-wide process beside it keeps its access, and no later domain widens the narrow one again.

## Design decisions

- The probes were to run from an untracked work folder, where nothing may be built.
  So the sources are committed beside the report, as the earlier Landlock trials were, and built from the repository root.
  Only the binaries and run directories sit in the work folder.
- `proxyprobe` runs its proxy in-process and starts each command as a child it waits on, so no probe leaves a background process.
- The timed medians of the real programs cannot separate the proxy's cost from network noise.
  `proxyprobe` therefore adds a loopback echo measurement, which isolates the proxy's per-connection cost.
- The Claude Code answers name the documentation pages they come from.
  The hook field tables were read through a page summary, which the report says.

## Merge danger

**Door:** two-way
**Blast radius:** docs
