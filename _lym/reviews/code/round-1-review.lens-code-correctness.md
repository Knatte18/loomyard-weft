```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes with a concrete input.

**Per-function list**

- `pushedGate`:
  - The fetch fails: it returns `""` and the wrapped error, and `run` returns the error. Correct.
  - `rev-parse` fails: same as above. Correct.
  - HEAD is not an ancestor of `origin/main`: it returns `""` and the refusal. Correct.
  - HEAD is A and on origin: it returns A. Correct.
- `run`, when signing is false (no key): `source` stays at its zero value, and `writeRelease` is never reached because of `if !signing { return nil }` at main.go:124. Correct.
- `run`, dev deploy: the whole block is skipped and nothing uses `source`. Correct.
- `run`, HEAD moves from A to B between `pushedGate` and `readReleaseSource` (during `syncPlugins`, `PrivateKey` or `readHubFarms`):
  - The source holds commit A with a plugin tar of tree B.
  - The build then stamps B, so `signRelease` sees B ≠ A and refuses. Correct, and the tar is never shipped.
- `run`, HEAD moves from A to B after `readReleaseSource` and before `go build` loads VCS data: the stamp is B, A ≠ B, and the deploy refuses with "deploy again". Correct.
- `run`, HEAD and the working tree move from A to B after `go build` stamped A but while it still reads and compiles sources:
  - The stamp is A, which equals `source.commit`, so it signs.
  - The binary can hold some files of B under a manifest naming A.
  - The old code refused this case, because the HEAD it re-read at signing time was B. **Defect (F1).**
- `run`, release gate after HEAD moved to B: `lym gate test` runs in `root`, which holds tree B. A passing gate then signs binary A, whose own sources were never tested. **Defect (F2).**
- `readReleaseSource`:
  - `marketplace.json` is missing: it returns the read error. Correct.
  - No `ly` plugin: it returns the refusal. Correct.
  - `ls-files` fails: it returns the wrapped error. Correct.
  - `WritePluginTar` fails: it returns the error. Correct.
  - The path is good: `pluginTar.Bytes()` is kept and not aliased afterwards. Correct.
  - The doc comment states the precondition "whose HEAD is commit", but nothing checks it. Its only safety net is the stamp check, which F1 does not cover.
- `writeRelease`:
  - `PrivateKey` errors: it returns the error. Correct.
  - The key is not found: it returns "deploy again". Correct.
  - `OfFile` errors: it returns the wrapped error. Correct.
  - `WriteRelease` gets `bytes.NewReader(source.pluginTar)`, a fresh reader. Correct.
- `signRelease`, `builtRevision == ""`: it returns the `-buildvcs` refusal. Correct.
- `signRelease`, `builtRevision` "deadbeef" and commit "c0ffee": it returns "deploy again". Correct as far as the message goes.
  - The refusal claims a HEAD move is the only cause. An installed lym that the rename did not replace, for example one another deploy overwrote between install and signing, would give the same mismatch. That cause is outside this lens's evidence, so I raise no finding for it.
- `signRelease`, the stamp equals the commit but `Modified` is true: it signs. The modified flag is ignored (release.go:213-217 reads only `stamp.Revision`). This is folded into F1, since a move during the build's VCS load surfaces as `vcs.modified=true`.

**Findings**

- **F1.** BLOCKING, design.
  - Location: `tools/deploy/main.go:72` and `tools/deploy/release.go:118`.
  - Summary: reading the commit before the build removes the one check that caught a tree moving during `go build`.
  - Evidence: a landing that moves the working tree after Go has read its VCS stamp, but while it is still compiling, yields a lym stamped A that may hold B's sources. `signRelease` compares only `builtRevision` with the commit read earlier and ignores `stamp.Modified` (release.go:213-217), so it signs a release of A whose binary need not be built from A. Before the diff, re-reading HEAD at signing time refused this case.
- **F2.** MEDIUM, design.
  - Location: `tools/deploy/main.go:128-137`.
  - Summary: after HEAD moves, the release gate runs `lym gate test` in `root` on tree B, and the deploy then signs commit A.
  - Evidence: `releaseGate.Dir = root` at main.go:129, then `writeRelease(source, …)` at main.go:138. The tests that passed are B's, not A's, so a test that fails on A but passes on B, such as a fix that B landed, does not stop A's release.
  - The summary's claim that the gate tests "a superset" holds for history, not for A's code.

Tool calls: none. Throwaway repositories created: none.
