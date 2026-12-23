```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over `tools/deploy`, read-only.

**List: function or branch, case run, result**

| Function / branch | Case | Result |
|---|---|---|
| `run`, dev | `-dev` | correct: same build, install and output as before |
| `run`, `resolveDest` now first | GOBIN and GOPATH both empty | correct: fails before anything changes |
| `deployProduction`, no key | sync, build, warn; `PrivateKey` fails | correct: a key error now stops before the sync |
| `deployProduction`, signing | `MkdirTemp` fails | correct: nothing touched |
| deferred `lymtemp.Remove` | `run` returns an error, then `os.Exit` in `main` | correct for the directory; it strands a listener, see finding 2 |
| `buildInto`, `buildAndInstall`, `reportInstall`, `warnOfOtherLyms` | build fails; `dest` missing at stat | correct, as before |
| `signedDeploy.run`, build | build fails | correct: nothing changed |
| `run`, HEAD moved before or during the build | HEAD is B, commit is A | correct: `checkUnmoved` stops it |
| `run`, gate red | exit 1 with `lym` installed | correct |
| `run`, gate red | no `lym` installed | wrong hint, see finding 4 |
| `lymForGate` | `dest` missing; stat fails with EACCES | correct selection and error |
| `runReleaseGate` | binary cannot start | correct: error returned and wrapped as a gate failure |
| `checkUnmoved` | moved; dirty; git fails | correct |
| `installAndSign`, lock or hub read fails | EACCES | nothing installed, but the message does not say so, see finding 3 |
| `installAndSign`, `syncPlugins` or copy fails | ENOSPC | state half changed and not reported, see finding 3 |
| `installAndSign`, bin directory missing | fresh `~/go/bin` | wrong, see finding 1 |
| `installAndSign`, `writeRelease` refuses | no serial floor | correct message |
| `copyExecutable` | copy or close fails | correct: `installBinary` removes the temporary file |
| `writeRelease`, `signRelease`, `readHubFarms` after the parameter changes | stamp mismatch; empty hub list | correct |

**Findings**

1. **MEDIUM, design**, `tools/deploy/signeddeploy.go:171` (`copyExecutable`, called at line 100)
   - **Summary:** a signing deploy to a bin directory that does not exist fails after a green gate, with the plugins already synced.
   - **Before:** `go build -o <bin>/.lym.deploy-<pid>` wrote straight into the bin directory. The go command creates a missing target directory (`GOROOT/src/cmd/go/internal/work/exec.go:1614-1620` and `1988-1994`).
   - **Now:** `os.OpenFile` creates no directory. `lymForGate` reads the missing `dest` as "no lym installed", the built `lym` runs the whole gate, `syncPlugins` replaces the plugins, and the copy then fails with ENOENT. A re-run fails the same way.
   - **Test:** `newDeployFixture` creates `destDir` itself, which hides this.
   - **Fix:** create `destDir` before the copy, and drop that `MkdirAll` from the fixture.

2. **MEDIUM, design**, `tools/deploy/main.go:92` with `tools/deploy/signeddeploy.go:122-124`
   - **Summary:** with no `lym` installed, the gate can start a farm listener that runs from the temporary build directory, which the deploy then deletes.
   - **Start:** the gate calls `ensureFarmListener` (`internal/gatecli/run.go:248`), which starts a detached listener from its own executable path (`internal/gatecli/pair.go`, `startFarmListenerUnderStartLock`).
   - **After a green gate:** `replace-listener` compares SHA-256 digests. The installed copy has the same bytes, so `ReplaceListener` answers `ReplaceStart`, which leaves a live listener alone (`lymnet/farmcore/listener.go`). The exception is a connected farm that awaits this release, where it is replaced.
   - **Effect:** once the directory is gone, the listener's watcher reads the failed stat as "unchanged" (`internal/selfexec/selfexec.go`, `changedTwice`), so a later install never drains it through that check. Its release install target is also the deleted path (`internal/gatecli/farm.go`, `farmReleaseMachine`).
   - **After a red gate:** the listener also stays, on the deleted path.
   - **Reach:** rare, but the gate's own error text sends the operator here by saying to remove `lym`.
   - **Fix:** end or replace a listener started from the build directory before removing it.

3. **LOW, consistency**, `tools/deploy/signeddeploy.go:84-105`
   - **Summary:** errors between the green gate and the signing do not say what changed on the machine.
   - A failed lock or hub read returns a bare error, though nothing was installed.
   - A failed `syncPlugins` can leave a plugin directory cleared or half copied, since `MirrorFiles` removes the target first.
   - A failed copy or rename leaves new plugins beside the old `lym`, for example `copy … no space left on device`.
   - The steps on either side do state it ("nothing was installed…", "lym is installed and no release is written").
   - **Fix:** wrap each with the state it leaves and "way forward: deploy again".

4. **LOW, consistency**, `tools/deploy/signeddeploy.go:62-66`
   - **Summary:** the red-gate message always offers "if the installed lym cannot run the gate at all, remove `<dest>`", also when no `lym` was installed and the built one ran the gate.
   - The file it names then does not exist.
   - **Fix:** add that clause only when `gateLym == dest`.

**Tool calls (2)**
- `lymnet/farmcore/listener.go`, `internal/selfexec`, and the listener start in `internal/gatecli/pair.go` and `run.go`: the context held only the facts struct and the callers, not the replace decision, the watcher's handling of a missing file or the path the listener starts from.
- `GOROOT/src/cmd/go/internal/work/exec.go` and `build.go`: the context did not show whether `go build -o` creates a missing directory.

I created no throwaway repository. I ran no deploy or test; findings 1 and 2 come from reading the code.
