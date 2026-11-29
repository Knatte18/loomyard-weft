```yaml
lens: fix-way-forward
outcome: reported
```

Lens: fix-way-forward, checking that every step, refusal and test row this round's fix added can be carried out and leads somewhere.

- **MEDIUM**: Constraints, the non-root mode now reads "A test starts it in an unprivileged user and mount namespace … where it mounts the RAM root's tmpfs for real", and the RAM root seam is gone.
  The D2 tier1 row runs "the start script carried by the command `lym gate farm pair` prints", and that script execs the installed server directly.
  A server started that way sits in no user namespace, so its tmpfs mount fails and the row's "the server connects" cannot be reached.
  Nothing tells the test to run the start script inside `unshare -Urm`, and the server has no step that re-enters such a namespace itself.

- **MEDIUM**: D10 criterion, "a start finding the RAM root already mounted keeps one mount … on a real tmpfs the server mounted in its user namespace".
  The tmpfs lives only in the mount namespace of the server that mounted it.
  When the test kills that server, the namespace and the tmpfs go with it, so the next start never finds the RAM root mounted.
  The row is reachable only if the test holds the namespace open and starts the second server inside it, for example with `nsenter -U -m -t <pid>`.
  Go cannot `setns` into a user namespace from a multi-threaded process, and the fix names neither step.
  The D7 re-exec case stays reachable, since the server keeps its namespace across the exec.

- **MEDIUM**: Open risks, the root `apt-get` recordings. The text says the outputs go "in a directory per answer under `internal/farmserve/testdata/apt-get/` (new), which the parent commits to the task branch".
  Septim's WSL2 holds no checkout of the repository.
  With D19's automount and interop off, it also has no Windows drive to copy files through.
  No step says how the files get from Septim to the parent; the parent's own Septim recordings arrived as pasted output.

- **MEDIUM**: Open risks, the held-lock recording: "while a second root shell holds the locks through `apt-get install jq` left at its confirmation prompt".
  The fixer marks two things unverified: whether that prompt holds the lock `apt-get update` takes, and whether `jq` makes `apt-get` prompt at all.
  If either fails, the recording shows only that no lock was held. No fallback way to hold the lock is named, so D8's retry of `apt-get update` on a held lock gets no stand-in answer.
  It also never says to answer no at the prompt. The next step, "on a distro that lacks `jq`", depends on that.

- **MEDIUM**: Constraints, "an implementation run that finds it refused stops and asks its parent", about the nested user namespace.
  The record offers the parent no alternative design, so the stop leads nowhere. A parent asked this question can only send the design back to Discussion.

- **LOW**: Constraints, "Septim's `9p` line and `wsl.conf` are the operator's recordings in the added Septim entry".
  The added entry gives `wsl.conf` flattened with " / " separators, "(one key per line in the file)". Turning that back into file lines means writing them by hand, which the stand-in rule forbids ("recorded lines only, never hand-written ones").
  The entry also names no version, which the rule requires beside every recording ("each naming its source, date and version").

No other added row or step is blocked. The `RLIMIT_CORE` skip leaves the repository's own rlimit calls alone: the only one is a `RLIMIT_DATA` call at `internal/proc/memorycap_linux.go:274`.

Tool calls:
- grep of the repository's Go and shell files for `RLIMIT_CORE`, `ulimit -c`, `Setrlimit` and `Prlimit`, to check whether the new seccomp skip breaks an existing rlimit call. My context held no code reads.
