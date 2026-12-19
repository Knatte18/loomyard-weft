```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix's changed code (`stateWatch` and `awaitState` in `farmkit.go`, and `stayLinked` in the peer service test).

no findings

Traced cases:
- **Farm directory missing at start:** the parent watch opens and the directory watch is retried. The wake on directory creation moves the watch to the record, and each read follows its watch.
- **Parent also missing:** the wait polls every 5 ms and retries the watches until one opens.
- **Directory already present (`WaitState`, `RestartListener`):** the record watch opens at once.
- **`ended`, read error and `t.Fatalf`:** the deferred `close` releases whichever watch is held at that point.
- **`stayLinked`:** `writeLink` runs the rounds one after another, so the line at `from+4` follows the send of round `from+3`.

I made no tool calls.
