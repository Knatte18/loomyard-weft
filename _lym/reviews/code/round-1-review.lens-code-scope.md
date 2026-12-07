```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: I traced the diff's changes to the board entry's goal points. Every change traces to a goal point or is forced by one that does. Each goal point is built.

**Decisions.** The answer key is the decision record alone, and it has no `Added after Discussion` entries.
- **G1:** `lym gate farm pair` names the missing toolchain source for a farm language and the command that makes it.
- **G2:** a gate call that keeps a tier local for the same reason names the source and the command the same way.

**Per change**
- **C1, pair line (G1).** `anchorToolchainLine`, the line `runFarmPair` prints, the `toolchain_unread` key in the JSON envelope, the new help text and the file header line (`internal/gatecli/pair.go`).
- **C2, gate-call bar (G2).** In `internal/gatecli/farmroute.go`, `farmBar`'s `BarNone` arm reads the worktree's toolchain first. The new `printed` result and `placeRun`'s `printed || e.asksForFarm()` make the call print the cause.
- **C3, listener's unread-anchor cause (G2).** This is the "same reason" seen from a gate call whose worktree is readable while the listener read none in the anchor. `State.ToolchainCause` gains a `build` argument (`internal/farmlisten/state.go`), and `worktreeTree.build` passes it in (`internal/gatecli/farmattempt.go`, `internal/gatecli/farmroute.go:386`).
- **C4, shared way forward (forced by C1–C3).** Each toolchain kind gets `wayForward(worktree, build)`, and `UnreadToolchainCause` and `toolchainWayForward` compose the cause (`internal/farmlisten/language.go`, `internal/farmlisten/node.go`). All three call sites need the source and the build command, and the per-worktree phrase replaces the anchor-only text. This also moves `dotnetSDKToolchain`'s text from the anchor's `global.json` to the named worktree's.
- **C5, way-forward clause removed from read errors (forced by C4).** The clause comes out of `uvInstallOf`'s error and the node-dist errors (`internal/farmlisten/language.go:86-89`, `internal/farmlisten/node.go:127,145-157`). Otherwise the composed cause would name the way forward twice. The commit message says so.
- **C6, listener log warnings (forced by C5).** `runFarmListen` and `farmExtraToolchains` (`internal/gatecli/farm.go:146-147,227`) logged the bare error. After C5 that error no longer carries the way forward, so these sites call `UnreadToolchainCause` to keep it.
- **C7, docs and package doc (forced by C1–C5).** `docs/gate-farm.md`, `docs/python-hub.md` and `internal/farmlisten/doc.go:33-35` would otherwise go stale.
- **C8, tests (forced).** The changes in `internal/farmlisten/state_test.go`, `internal/farmlisten/node_test.go` and `internal/gatecli/farmroute_test.go` follow from C2–C5's signatures and messages.

**Per decision**
- **G1:** built by C1, supported by C4, C5 and C7.
- **G2:** built by C2 and C3, supported by C4, C5, C7 and C8.

**Findings:** none.

**Tool calls:** none. My context already held the diff pieces, the decision record, the commit message and the call sites.

**Throwaway repositories:** none created.
