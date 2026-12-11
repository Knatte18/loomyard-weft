```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the Goal points it builds and each Goal point back to the changes.

**Per change:**
- **C1** — `relayEntry.Path` (`relay.go:43-44`), the path set in `send` (`module.go:182`), `removeForward` removing the file (`relay.go:119-132`) and `removeForwardFile` (`prune.go:112-121`). Builds G1: a forward file goes once its item is settled.
- **C2** — `forwardRetention` and `pruneForwards` (`prune.go:17-76`). Builds G1's retention bound and G3's sweep of what is past it.
- **C3** — `pruneAnswerers` and the live set built in `pruneFiles` (`prune.go:38-45`, `78-94`). Builds G2: an answerer's directory goes once its entry is gone. That covers an answer and a hand-on, since `addForward` drops the entry at `relay.go:115`. It also builds G3: a directory left by a crashed start goes on the next tick.
- **C4** — the prune step wired into `Tick` (`mailbox.go:44`) and its doc line (`mailbox.go:26`). Builds G3: the dobby's routine sweep, since `tickAutonomy` at `beamcli/dobbyautonomy.go:289` runs `Tick` each dobby tick.
- **C5** — `listDir` (`prune.go:96-110`). Forced by C2 and C3, which list directories that may be absent.
- **C6** — the test additions in `module_test.go` and `answerer_test.go`, and the helper `assertRemoved`. Forced by C1–C4.
- **C7** — `doc.go:121-123` and `docs/overview.md:2432-2433`. Forced: both describe the module's files and behaviour, which C1–C4 change.
- **C8** — the preamble of `docs/research/bug-hunt-sessions.md` and its entry in `docs/research/README.md`. Forced by `PATTERN-research-preamble`: a change that acts on a study updates both.

**Per Goal point:**
- **G1** (a forward file goes once settled, or after a bound): C1 and C2.
- **G2** (an answerer's directory goes once answered or handed on, or after the same bound): C3. It removes a directory as soon as no entry names it, which is sooner than the bound. A live entry is bounded by its answerer's deadline in `settleAnswerer` (`answerer.go:340-347`), so no directory outlives that.
- **G3** (the dobby's routine sweep or `lym cleanup` removes what is past the bound): C4, with C2 and C3. The Goal accepts either sweep, so not touching `lym cleanup` is fine.
- The decision record has no `Added after Discussion` entries (`_lym/discussion/decision-record.md`).

**Findings:** none. Every change traces to a Goal point or is forced by one that does, and every Goal point is built.

No tool calls made. No throwaway repositories created.
