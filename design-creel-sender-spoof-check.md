# Refuse a creel post whose claimed sender does not match its peer

`creel-sender-spoof-check` · Task · feature, creel · starting · Worktree-Create

Depends on: [`strand-broker-daemon`](design-strand-broker-daemon.md)

## Seen

tenter's lym-agent policy grants a tented session connect on every hub's creel socket, by design (ten:orch, 2026-12-11).
tenter therefore cannot stop a tented session from posting to creel under another strand's name; only creel's daemon can.

## Idea

The daemon checks each post's claimed sender against the peer it reads (SO_PEERCRED, pidfd, the strand identity record), and refuses a mismatch.
A test posts from a tented session under another strand's name and expects the refusal.