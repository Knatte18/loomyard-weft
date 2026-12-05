# Design the area's access in full: folders, network, the web per role, and one plain contract

`area-access-design` · Task · feature, cwd, shuttle, docs · running · Discussion-Write

## Aim (operator, 2026-12-05)

Get the area's access under real control, thought through in full before anything is built,
so the work does not turn into many tasks that rewrite each other.
The area is to be pitched to people outside lym, so its interface must be extremely clear:
what a lym process may do inside, a given set of folders,
and, strictly but plainly, what it can reach outside.
lym keeps running with and without an area.

## What the design settles

The Discussion settles all of these together, on the `closed-area` record (P7) and the Landlock trial reports under `docs/research/platform/`:

- **Folders.** In time every session runs in Landlock, and an agent reaches, for reading as well as writing, only the folders it is allowed, such as its own repository.
  The record has one domain per hub, so an agent can read every worktree of its hub; the design says whether and how a session is narrowed below that.
- **Network, the exit.** No site is blocked by default, since research needs the web.
  Preferred: an area process connects only to the port of one local proxy outside the area, through Landlock's TCP port rules,
  and the area's seccomp filter refuses UDP and raw sockets, so DNS and other traffic outside TCP stays shut.
  The proxy logs the host of every connection and adds only milliseconds.
  An operator strict about network access narrows the proxy in config to a list of sites, such as GitHub, Wikipedia and the Linux docs.
  The gap a port rule leaves is any other host that listens on the same port.
  The design also settles Claude's own API, and whether the host alone is enough with HTTPS, without opening the TLS.
- **Network, the log.** Tool hooks log each WebSearch query and each WebFetch URL with its session and run, at no cost in tokens;
  Claude's WebSearch runs on Anthropic's side, where no proxy here sees it.
  Hooks are a log, never a barrier, since an agent can reach the web through the shell.
- **Who may use the web.** Which roles get WebSearch and WebFetch at all, and the proxy enforcing the same.
  Options put to the operator: research runs, Discussion and the orch get the web and every other role none;
  or only research runs; or every role, logged.
- **Helpers.** Modules for a kind of access, such as the prowler plugin's skills, stay helpers an agent may use, never the only way out:
  a gateway agents must call as tools of their own would cost tokens and time on every lookup.
- **The contract.** One contract, printed by one verb such as `lym area show`, lists for a hub and for one session
  each folder it may read and write, each host exit by name, each socket, and the network's proxy and site list.
  It is read from the ruleset the area enforces, never written by hand beside it,
  and a doc page states it for a reader who has never used lym.
