# Prove on Neve the Landlock port rule, the UDP refusal, a logging proxy and per-session folders

`area-access-probes` · Task · research, cwd, process · running · Code-Burler-Review

## Aim (operator, 2026-12-05)

Before the area's access is designed, prove on Neve exactly the mechanisms the `closed-area` notes rest on,
so the design is thought through once and no chain of tasks rewrites itself.
The report goes under `docs/research/platform/` and answers each question below with what was run and what it showed.

## Questions

1. **Landlock TCP port rule.** A process under a Landlock ruleset that handles `LANDLOCK_ACCESS_NET_CONNECT_TCP` and allows one port:
   does its connect to that port succeed on loopback and on a remote host, and is a connect to any other port refused, loopback included?
2. **Seccomp refusing UDP and raw sockets.** With a filter that refuses `socket` for `SOCK_DGRAM` and `SOCK_RAW` on `AF_INET` and `AF_INET6`:
   what breaks besides DNS, and does a program that is given an HTTP proxy, such as `curl`, `git` over HTTPS and `go mod download`, still work through it?
3. **The proxy.** A minimal HTTP CONNECT proxy outside the ruleset, which logs the host of each connection:
   what it sees for `curl`, `git` over HTTPS and `go mod download`, and the time it adds per connection.
4. **Claude Code and the web.** From Claude Code's documentation alone:
   whether WebSearch and WebFetch run on Anthropic's side or on this machine,
   whether Claude Code honors `HTTPS_PROXY` for its own API traffic,
   and whether a PreToolUse hook receives the WebSearch query and the WebFetch URL.
   Mark each answer as read in the docs, not tested.
5. **Narrowing a session's folders.** Whether a process inside a hub-wide Landlock domain can restrict itself further to its own worktree,
   so one session reads only its own folders, and what the existing reports under `docs/research/platform/` already answer of this.

## Who runs what

The writer runs every probe itself, as small standalone Go binaries and shell commands in a folder of its own under `.scratch/`,
never inside a hub's area and never against a running hub.
No probe launches a Claude session; question 4 is answered from documentation alone.
No standing rule is lifted.

## Cap

One machine, Neve, on its running kernel.
Each probe of questions 1 to 3 runs three times; the proxy timing takes the median of 20 connections per program.
Question 4 reads documentation only, and question 5 runs one probe three times.
