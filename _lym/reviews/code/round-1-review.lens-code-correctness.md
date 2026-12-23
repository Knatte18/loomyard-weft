```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the functions and branches changed by commit 6f436017d.

**List: function or branch, case run, result**

`writeNewBeamSettings` (`internal/loomcli/pawlwiring.go:285`):
- **`ReadOriginFor` fails:** the error is returned before any write. Correct.
- **No origin record:** returns nil, and `MarkBeam` then refuses with its way forward. Correct.
- **Pair already marked, `pull_request: review` set by the operator:** returns before `Set`, so the value stays. Correct.
- **No `beam.yaml`:**
  - `OwnAccountFile` returns "" for both keys, so `Unset` is skipped and its absent-file error is never reached.
  - `Set` goes through `setSparse` with nil bytes, `parseMappingRoot` gives a nil root, and a new mapping holding only `pull_request` is written. No other key is pinned.
  - The file now exists, so `git add` and `git commit` match a path. Dropping the `AnchoredPathHasContent` guard is safe. Correct.
- **File `account: A`, `task_account: B`, `pull_request: trail`, `max_runs: 3`:** both accounts are removed, `pull_request` is replaced in place and `max_runs` is kept. Correct.
- **File holding only account keys:** `Unset` leaves a comment line. By my reading `Set` then starts a new mapping and writes the one key, but I did not run this case. Correct.
- **File already at `off` with no accounts and committed:** the rewrite may be byte-identical. `git commit` then fails, the cached diff is clean, and `StageAndCommit` returns no commit and no error. Correct.
- **Malformed inherited `beam.yaml`:** `OwnAccountFile` returns the parse error, wrapped with the key and slug. Beam-Up halts and nothing is written. Correct.
- **`_lym` missing at the anchor:** `FindBaseDir` inside `Set` returns an error that is wrapped and returned. Correct.
- **`Unset` succeeds, `Set` fails:** the file lacks the accounts and is uncommitted. The pair is still unmarked, so a resume runs `Set` and commits. Correct.
- **`Set` succeeds, commit fails:** the pair is still unmarked, so the next call rewrites the same value and commits it. Correct.
- **Commit succeeds, `MarkBeam` fails before its write:** the next call repeats the write with no new commit, then marks. A value set in between is replaced, as the doc comment states. Correct.
- **`MarkBeam` writes the mark, its own commit fails:** the settings are already committed, and the next call skips them. Correct.
- **`off` as a YAML word:** the value reads back as the string `off`, which the changed test asserts, and the setting accepts it. Correct.
- **Worktree-local file sets `pull_request`:** the tracked file still gets `off` and the local file wins, as the doc comment states. Correct.
- **No Bolt checkout (`dirs.Board` empty):** `Set` would scaffold the whole template into the worktree file. I treat this as unreachable, since a pawl run needs the board that checkout holds. Not a finding.

Pairs created already marked:
- No production caller of `Topology.Add` that my search shows sets `AddOptions.Beam`.
- A new beam therefore always reaches Beam-Up unmarked, and the write is not skipped.
- An adopted pair keeps the mark its origin record carries, so an existing beam is not overwritten. Correct.

`MarkBeam` closure (`internal/loomcli/pawlwiring.go:99`):
- A settings error returns before the mark. Correct.

`configChangeNotice` (`internal/landingshed/finalize.go:897`):
- **Beam landing, base `trail`, tip `off`, parent `trail`:** left out. Correct.
- **Beam landing, base `trail`, tip `review`:** also left out, which matches the goal's "its config-change notice does not name it". Correct.
- **Task landing with the same contents:** named, with all three values. Correct.
- **Key absent at base and parent on a beam landing:** left out by the older rule as before. Correct.
- **Read or parse failure:** those paths are unchanged. Correct.

`NewBeamSettingsSubject` (`internal/loomcore/runnotices.go:56`):
- Slug `b1` gives the asserted subject. Correct.

`createCmd` (`internal/beamcli/cli.go:745`):
- Only the help text changed, with no change in behaviour.

**Findings**

None.

**Tool calls**
1. Searched for callers that create a pair already marked a beam, and read `_lym/config/sparse`. My context showed `add.go` reading `opts.Beam` but not who sets it, and the sparse marker's content was unread.
2. Read `parseMappingRoot`, the scalar branch of `SetSparse` and `FindBaseDir`. My context ended before the plain-scalar write and did not show how an empty file is parsed.

I created no throwaway repository.
