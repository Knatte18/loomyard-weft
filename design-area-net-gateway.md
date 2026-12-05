# An area logs and steers the web through hooks and one local proxy, never through tools of its own

`area-net-gateway` · Note · feature, creel, cwd

Depends on: [`closed-area`](design-closed-area.md)

## Seen (operator, 2026-12-05)

Blocking an area's network by site is too strict: much of what research needs sits where nobody knows in advance.
The closed area's design leaves TCP and UDP open (D16), so nothing records what an agent reached.
A gateway agents must call as tools of its own would cost tokens and time on every lookup, so the agents keep their usual tools.

## Idea

The agents keep their usual tools, and lym sees and steers the traffic in two cheap layers:

- **The log, from hooks.** A tool hook already sees each WebSearch query and each WebFetch URL before it runs,
  and lym logs them with the session and run, at no cost in tokens.
  Claude's WebSearch runs on Anthropic's side, so no proxy on this machine would see it; the hook does.
- **The exit, a proxy.** An area process has no network of its own but one local proxy outside the area,
  which logs the host of every connection, git, package downloads and shell `curl` alike, and adds only milliseconds.
  It blocks no site by default.
  An operator strict about network access can narrow it in config to a list of sites, such as GitHub, Wikipedia and the Linux docs;
  the proxy then refuses and logs every other connection, and the area contract names that list.

Modules for a kind of access, such as the prowler plugin's skills for GitHub and Reddit, stay helpers an agent may use, never the only way out.

Questions the design answers:

- Claude's own API: through the proxy or as a fixed exit.
- HTTPS shows the proxy only the host, not the path: whether that is enough beside the hooks' log, without opening the TLS.
- How the area keeps every other connection out.
  Preferred, with no network namespace: Landlock's TCP rules, which filter by port and not by address,
  let an area process connect to the proxy's port alone,
  and the area's seccomp filter refuses UDP and raw sockets, so DNS and other traffic outside TCP stays shut.
  The gap left is any other host that listens on that same port.
- How the log is read and kept, beside the event record.
