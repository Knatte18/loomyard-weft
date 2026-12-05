# An area's only way to the network is one logging local proxy

`area-net-proxy-exit` · Note · feature, cwd, process

## Seen (operator, 2026-12-05)

Blocking an area's network by site is too strict: research needs the web, and much of what it needs sits where nobody knows in advance.
The `closed-area` record leaves TCP and UDP open (D16), so nothing records or steers what an agent reaches.
A gateway agents must call as tools of their own would cost tokens and time on every lookup, so the agents keep their usual tools.

## Idea

An area process connects only to the port of one local proxy outside the area:
Landlock's TCP rules (ABI 4 and later) filter by port, not by address, so they can allow that one port alone,
and the area's seccomp filter refuses UDP and raw sockets, so DNS and other traffic outside TCP stays shut.
The proxy is the one way out: it logs the host of every connection, git, package downloads and shell `curl` alike, and adds only milliseconds.
It blocks no site by default.
An operator strict about network access narrows it in config to a list of sites, such as GitHub, Wikipedia and the Linux docs,
and the proxy then refuses and logs every other connection.
Helpers for one kind of access, such as the prowler plugin's skills, stay helpers an agent may use, never the only way out.

## Probed (area-access-probes, 2026-12-05)

`docs/research/platform/area-access-probes-2026-12.md` tried these mechanisms on Neve; nothing is built.

- The port rule holds for plain TCP, loopback included, but not for Multipath TCP:
  an `IPPROTO_MPTCP` socket connects past it, and the UDP and raw filter probed does not refuse such a socket.
  As drawn above, the port rule and that filter therefore do not make the proxy the only way out.
- The filter breaks `ping`, Go's own resolver and every name lookup over UDP.
  Given the proxy in their environment, `curl`, `git ls-remote` over HTTPS and `go mod download` succeed.
- The proxy sees host and port, never the path. Its own cost on loopback was 44 to 110 µs per connection.
- Read in Claude Code's docs, not tested: Claude Code honors `HTTPS_PROXY` for its own traffic, SOCKS excepted.

## Open points

- The Multipath TCP gap: whether refusing `socket` with `IPPROTO_MPTCP` closes it, and whether lym's own Go code ever connects over it.
- io_uring: whether the filter should refuse `io_uring_setup`, since an io_uring socket operation makes a socket past a filter on `socket`.
- The gap a port rule leaves: any other host that listens on the proxy's port.
- Claude's own API: through the proxy or as a fixed exit.
- With HTTPS the proxy sees the host, not the path: whether that is enough beside the hooks' log, without opening the TLS.
