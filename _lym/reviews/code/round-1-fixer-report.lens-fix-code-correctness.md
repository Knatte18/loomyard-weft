```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this round's fix changed (lens fix-code-correctness).

no findings

I stepped through each change against what my context holds, and made no tool calls:

- **Lease test (`connection_test.go`):** a send left unread trips the 10s timer, the close frees it, and `!stop.Stop()` fails the test. The red-check showed this.
- **`startRun` test:** a synchronous send is freed by the close, and `receiveEach` then fails.
- **`TestMux`:** `next()` calls `t.Fatal` from the test goroutine, and a dropped frame fails after a minute.
- **`TestReceive`:** the two-minute case lies past every row's bound. A late reading goroutine only writes to `recordingTB`, never to the finished `t`.
- **`pipeDial`:** `SetDeadline` now bounds writes as well as reads, and no caller in my context needs to write past a minute.
