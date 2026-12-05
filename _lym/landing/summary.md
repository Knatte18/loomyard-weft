# Research: probe the area's network exit and per-session folders on Neve

The planned design for the closed area, the sandbox that confines agent processes, has two parts not yet built.
Its network exit is a Landlock TCP port rule, a seccomp filter refusing UDP and raw sockets, and one logging CONNECT proxy.
Its per-session folders are a Landlock domain nested inside the area's own domain.
This change tries those mechanisms on Neve before either is designed.
The kernel (7.3.0-1007-oem), Landlock ABI (11) and Go version (1.26.8) are stated in the report;
the probes' data files do not record them, so they are not reproducible from the diff.
It adds no production code.

## What changes

- `docs/research/platform/area-access-probes-2026-12.md` reports each question with what was run and what it showed,
  and `docs/research/README.md` indexes it.
- `docs/research/platform/area-access-probes/` holds the probes and their raw output:
  `confine`, `netprobe` and `proxyprobe` as standalone Go programs, `folders.sh`, `run.sh` that builds and runs them three times,
  and the output of each run under `data/`.

## Results

- **Port rule.**
  It holds for plain TCP: the allowed port connects on 127.0.0.1, ::1 and a remote host, and any other port gets `EACCES`, loopback included.
  It does not hold for Multipath TCP.
  A socket made with `IPPROTO_MPTCP` connects past the rule, on loopback and remote alike,
  and the UDP filter tested here refuses only `SOCK_DGRAM` and `SOCK_RAW`, so it does not refuse such a stream socket.
  The report also says the area's current filter does not refuse it; no probe here ran that filter, so that line is unmeasured.
  The rule names a port, not an address, so the proxy's port is open on every host that listens there.
- **UDP and raw filter.**
  Besides DNS it breaks `ping` and Go's own resolver.
  Given the proxy in their environment, `curl`, `git ls-remote` over HTTPS and `go mod download` all succeed,
  under the filter alone and under the filter with the port rule.
- **Proxy.**
  It saw `github.com:443` for curl and git, and `proxy.golang.org:443` once and `sum.golang.org:443` four times for `go mod download`.
  It sees host and port, never the path.
  Its own cost on loopback is 44 to 110 µs per connection:
  direct medians of 26 to 80 µs against proxied medians of 70 to 190 µs over three runs.
  For the real programs the median of 20 runs, direct against proxied, was 220 to 313 ms against 225 to 291 ms for curl,
  470 to 523 ms against 430 to 512 ms for git, and 360 to 487 ms against 364 to 460 ms for `go mod download`;
  the differences of −62 to +29 ms change sign between runs, within the network's spread.
- **Claude Code and the web.**
  Read in the docs, not tested: WebSearch runs on Anthropic's side, and the docs do not say where WebFetch fetches the page.
  Claude Code honors `HTTPS_PROXY` for its own traffic, SOCKS excepted.
  A PreToolUse hook receives WebSearch's `query` and WebFetch's `url`.
- **Narrowing folders.**
  A process in a hub-wide domain can nest a domain granting only its own worktree with no privilege beyond `no_new_privs`.
  It then can neither read nor write a sibling worktree nor list the hub root.
  The narrowing binds only that process and its children, and no later domain widens it.

## Design decisions

- Every probe ran from a plain shell in a work folder outside the tracked tree and outside any running area.
  No running agent process was restricted and no Claude session was started.
- The proxy runs in its own process outside every ruleset, so the timing compares a direct run with a proxied run under the filter and the rule.
- The report is marked `open`, with the open points it leaves:
  whether refusing `socket` with `IPPROTO_MPTCP` closes the gap, whether the Go code of the `lym` command in this tree connects over Multipath TCP,
  whether the filter should refuse `io_uring_setup`, and whether WebFetch's request leaves this machine.

## To check by hand

- The WebFetch answer is open: only a session behind the proxy shows whether its request leaves this machine.
- The hook field tables for WebSearch and WebFetch were read through a summary of the hooks page, not verbatim.
- The probes ran on one machine and one kernel; the report's results hold for Neve's running kernel only.
- Refusing `IPPROTO_MPTCP` sockets was not tried, and a Go dialer's use of Multipath TCP was not run beyond the plain-TCP programs.
- The report's claim that the area's current filter lets a Multipath TCP socket through (`area-access-probes-2026-12.md:49`)
  rests on no probe in this change.
- The report's wording "hub" and "lym production code" (`area-access-probes-2026-12.md:37`, `:258`) is not defined in the report.
- What a session's nested domain must also grant (git directory, account directory, toolchains, caches) was not tried.

## Merge danger

**Door:** two-way
**Blast radius:** docs
