```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes on a concrete input.

**Per function or branch: the case I ran, and the result**

- **`hubgeom.NarrowedSession`, no `LYM_AREA_NARROWED`:** answers `("", false)`. Correct.
- **`NarrowedSession`, mark set, strand `ly:pair-slug:darn`:** `agentname.Parse` takes its 3-part branch, Slug is `pair-slug`, so it answers `("pair-slug", true)`. Correct.
- **`NarrowedSession`, mark set, strand `no-name`:** Parse returns an error, so it answers `("", true)`. Correct. In practice this case cannot happen: `areaengine.NarrowsToPair` already refuses a name that does not parse before any session narrows.
- **`NarrowedSession`, mark set, strand `ly:orch`:** 2-part name, so it answers `("", true)`. Correct as written, and in practice this case cannot happen either: an orch or prime session never narrows.
- **`RefuseHubDaemonFromNarrowedSession`:** answers nil when not narrowed. When narrowed it answers an error naming the daemon and a way forward. Correct.
- **`RefuseSpawnOutsideArea` through creel `spawnDaemon` and dobby `Spawn`:** the narrowed refusal still runs first. creel wraps it as `creel: hubgeom: …hub-wide daemon…; way forward: …`, and nothing starts. Correct.
- **`startFarmListener`, narrowed:** it refuses before `MkdirAll` and before taking the lock, so no state is left behind. Correct.
- **`ensureFarmListener`, narrowed, listener live:** `readListener` reads under `Bolt/.lym/farm`. That directory is readable, because the narrowed ruleset grants the whole Bolt checkout (`areaengine/session.go:117`). It answers nil and nothing is refused. Correct.
- **Same call, narrowed, no listener live:** refused. In `run.go:211-212` this prints "cannot start the farm listener, so the tiers run on this machine: …" and the tiers fall back to this machine. Correct.
- **Same refusal in `lym gate farm pair` (`pair.go:261-262`):** the message carries two ways forward, and the last one is wrong. See finding 1.
- **Same refusal in `lym gate farm start` (`farmssh.go:327-328`, through `farmssh.go:463`):** same two-ways-forward problem. See finding 1.
- **`starter.start`, narrowed with slug `pair-slug`, own pair target (Slug `pair-slug`, Pair true):** the check passes and the normal start conditions are read. Correct.
- **`starter.start`, narrowed, another pair, or board / landing / prime:** answers `false, nil` before any read. With ifAhead set, no ledger entry is written; the dobby's tick recomputes whether the target is ahead and writes the entry. Correct.
- **`starter.start`, narrowed with empty slug, pair target with Slug `x`:** `x != ""`, so nothing starts. Correct.
- **Own pair's pusher started from a narrowed session:** its lock (`Bolt/.lym/pusher`), its runproc dir (`Bolt/.lym/runproc`) and its records worktree all lie in the narrowed grant. Correct.
- **`hubPeersDeps.readPeer`, narrowed:** each peer gets a single `unreadable` entry and no other fields. The `rows` dependency ignores its own errors, and `parentCommits` reads only the caller's own pair. Correct.
- **`hubPeersDeps.readRecord`, narrowed:** answers the error. `peers show` refuses with "read the &lt;record&gt; of "&lt;slug&gt;": pair: this session is narrowed…; way forward: ask a session…; way forward: "lym loom peers" lists the in-flight peers". It is correct, but carries two ways forward. See finding 2.

**Findings**

1. LOW, class `design`, `internal/gatecli/pair.go:261-262` and `internal/gatecli/farmssh.go:327-328`.
   - **Summary:** in `lym gate farm pair` and `lym gate farm start`, the narrowed refusal from `startFarmListener` is wrapped as `start the farm listener: %v; way forward: re-run the same command`. The printed message therefore ends with a second way forward telling the user to re-run the same command, which would be refused again the same way. That contradicts the refusal's own way forward ("start it from a session that keeps the area's domain").
   - **Context:** the change description claims these two verbs "refuse with the way forward".
   - **Evidence:** `pair.go:262`, `farmssh.go:328`, and `hubgeom/areaboot.go` `RefuseHubDaemonFromNarrowedSession`.
2. NIT, class `consistency`, `internal/loomcli/peers.go`, the show verb's `refuse` at line 212 together with `peersNarrowedReason`.
   - **Summary:** `peers show` from a narrowed session prints two ways forward. The second one, "lym loom peers lists the in-flight peers", points at a verb that, from this session, lists every peer only as unreadable.
   - **Evidence:** `peers.go:210-213` and `peers.go:56-58`.

Throwaway repositories created: none.

Tool calls:
1. One Bash call that read four things my context lacked:
   - `pair.go:255-270`, how `lym gate farm pair` wraps a listener start error;
   - the callers of `startFarmOverSSH` and `startFarmInBackground`, the farm start paths beyond `ensureFarmListener`;
   - `farmPaths` and `readListener`, to tell whether a narrowed session can read the listener's record;
   - the `FarmDir` grant and the 3-part branch of `agentname.Parse`, which the slug derivation relies on.
