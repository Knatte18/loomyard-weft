```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code changed by the F1–F6 fix (`fix-code-correctness` lens).

No findings.

Inputs walked through `readPeer`, `gone`, `close`, `serveClient`, `peerRefusal`, `exitedPeerRefusal` and the `runFarmListen` guard:

- **Peer read:** a live peer, a reaped peer (`EINVAL`/`ESRCH`), `ENOPROTOOPT`, a failed `SO_PEERCRED` with a pidfd already open, another pidfd errno such as `EMFILE`, and failed `/proc` reads. Each closes the pidfd or hands it to the deferred `close`, and no failure makes a tented peer count as untented.
- **Placement:** a hung `PeerWorktree` with the caller leaving or the listener stopping, an empty root, and a placement error. The abandoned goroutine reads only `peer.pid`, so closing the pidfd does not race it.
- **Callers:** the one `peerRefusal` caller is updated, and the non-Linux stubs cover `readPeer` and `gone`. The in-repo listener start in `pair.go` already passes the same guard as the new one.
- **Tests:** the fix added none.

Outside my lens, for the consistency check: `farmlisten/doc.go` and `PATTERN-gate-farm.md` say without qualification that an exited process is refused. On a kernel with no `SO_PEERPIDFD` (`ENOPROTOOPT`) it is not, which only the `readPeer` comment says (LOW).

Tool calls: none.
