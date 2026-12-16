# Tenter start check outlasts drift's 30s capture start window on a git store with many loose objects

`tenter-check-slow-loose-objects` · Task · bug, drift, shuttle · draft

Depends on: [`area-trial-sandboxes-round-3`](design-area-trial-sandboxes-round-3.md)

Imported from [issue #479](https://github.com/Knatte18/loomyard/issues/479).

The check of a tenter start takes longer than the drift capture child's 30s start window when a guarded git object store holds thousands of loose objects, so Drift-Baseline halts on every attempt.

**Seen** on 2026-12-16 in the lym-csharp hub, lym build f1b57e31a04a, run `cs-quantity-iszero`:

```
drift capture halt: drift defer halt: the baseline capture did not start: drift: the capture child did not record its start within 30s on each of 2 starts, and each was ended
```

- Two steps halted this way, with two starts each.
- Each capture child's trace ends at `tenting: spawning a check of a tenter start`, and its `capture-child-*.log` is empty.
- During a third step, the process list showed the probe in `find <hub>/lym-csharp-weft/.git/objects -mindepth 1 ... -exec sh -c ...` at 4s after the child's start, and the same `find` process was still running at 23s.
- That object store holds 5196 loose files in 259 directories, every file read-only as git writes them. The prime's own store holds 200.

**Cause, from reading `probeScript` in `internal/tenting/tenting.go`; not timed in isolation:**
a file the user owns without the owner write bit goes to `opens`, which runs `ls -ldL` and then `chmod` for each file.
Git writes every loose object read-only, so each one costs at least two new processes, over ten thousand for this store.
The comment above the script says every other entry costs no new process, but in a git object store nearly every file is the expensive case.

**Expected:** the check's time does not grow with the number of loose objects in a guarded store, or the capture's start window does not count the check's time.

**Workaround:** none applied. `lym drift defer` gets past the halt but drops the run's regression baseline.

Related: #358, the same 30s window missed for a cause not identified there.
