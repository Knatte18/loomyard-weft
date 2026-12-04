```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the `Serve` accept-retry change (F1) and the attach socket-path change (F2).

No findings.

- **F1, transient error:** `*net.OpError` unwraps through `os.SyscallError` to the `Errno`, so `errors.Is(err, syscall.EMFILE)` matches. The branch logs, waits 100 ms or returns nil on `ctx.Done`, then continues the loop.
- **F1, shutdown:** `ctx.Err()` is checked before the transient test. A listener that the context-cancel hook closes therefore still returns nil. A listener closed by anything else returns `net.ErrClosed`, which is neither a timeout nor in the errno list, so `Serve` returns the error as before.
- **F1, episode use:** the `logger.Episode` is used only from the accept loop's single goroutine, so its lack of concurrency safety is not an issue. `Recover` does nothing outside an episode.
- **F1, build:** `syscall.ENOBUFS`, `ENFILE`, `ECONNABORTED`, `EMFILE` and `ENOMEM` all exist on the non-Linux builds of this untagged file. `go vet` passed in the session, so there is no import cycle with `logger`.
- **F2:** `becomeAttachClient` now dials `filepath.Join(answer.TmuxSocketDir, target.socket)`, where `target.socket` is `p.hubKey`.
  - `answer.TmuxSocketDir` is built at `attach_linux.go:91` as `AreaRoot/tmux-<uid>`.
  - The supervisor dials `AreaRoot/tmux-<uid>/<HubKey>` at `supervisor.go:203`.
  - The client's socket therefore always lies inside the directory its extra Landlock rule grants.
- **F2, callers:** the `--socket` flag has no other reader, and `tmuxDirPrefix` is still used in `geometry.go`.

No test was added or changed, so there is nothing to red-check. This lens has no visible test that drives `Serve` with a failing listener, which matches the review's instruction to add none.

Tool calls: none; my context already held every changed file.
