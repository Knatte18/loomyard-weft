```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes on concrete inputs.

**Cases run**

- **`Judge` / `rowOf`**
  - `config` with `--print` plus `--set` picks the write row, which then refuses `--print` as undeclared: correct.
  - `config` with `--layer` alone picks the read row, and `judgeConfigRead` refuses it: correct.
  - An unknown row is refused before the caller is judged: correct.
- **`judgeCaller`**
  - An empty target, an empty or unparseable caller, a caller in the prime (no slug), its own hub, an unlisted target and a `SandboxesErr` each give the matching refusal: correct.
- **`readFacts`**
  - A caller that is not permitted returns zero facts, which `judgeCaller` refuses first.
  - A `primeOf` error sets both the worktree and the tenting error, so writes refuse and slug rows refuse: correct.
- **`judgeShape` / `judgeNeed`**
  - A slug on `board list`, and `loom status` with no slug: correct.
- **`judgeFlags`**
  - `--body-file`: correct. `--label` twice is allowed (repeated flag): correct. `--why` twice is refused: correct. `--no-wait=maybe` is refused: correct.
- **`judgeSlug` / `isPlainName`**
  - `../x`, `a/b`, `.`, `x\y` and an empty optional slug: correct.
  - A slug on the list whose worktree is prunable is admitted, and the child then fails on its working directory. Acceptable.
- **`judgeConfigRead`**
  - `--print=false` alone is refused: correct.
- **`judgeTenting`**
  - The on, off, n/a and unreadable states, and the tenting-on request on an untented sandbox: correct.
- **`isTentingOnRequest`**
  - `--set tenting=true --why x` with no `--layer` (two flags) is refused; the way forward names `--layer default`: correct.
  - Set, set, why: `layer` stays false, refused: correct.
- **`judgeConfigWrite`**
  - `creel`, `env`, an unknown module, `--set novalue`, and `--layer local` / `--layer machine`: correct.
  - No `--layer` in the prime: `selectedLayer` in `internal/configcli/hubwide.go:191` picks the default layer, so it is correct.
- **`judgeKey`**
  - `codex.home`, and `--unset` of `home` (the launch-prepared check runs both ways): correct.
  - `--unset shuttle.tenting`, `tenting=false` and `tenting=True` (decodes to boolean true, admitted): correct.
  - `--unset loom.code`: the under-entry check finds the first guard key in sorted order: correct.
  - An empty key: not covered, refused: correct.
- **`uncoveredKeyRefusal` / `movedKeyName`**
  - An old `MovedKeys` entry with a suffix maps to the new path plus the suffix: correct.
  - A key `MovedAway` holds is handed to `configengine.MovedAwayName`: correct.
- **`holdsEnvMarker` / `scalarHolds`**
  - A plain marker, `"\x24{env:X}"` inside a list, `"\u0024{…}"`, invalid YAML with no raw marker, and the marker in a mapping key: all correct.
  - A multi-document value is consistent with how the config write itself decodes it.
  - `!!binary`: `Resolve` sees base64 text, so nothing expands: correct.
- **`confinesMost`**
  - `true`, `yes` (decodes to a string, refused) and an empty value: correct.
- **`childArgs`**
  - A payload opening with `-`, the `loom resume` slug (left out), the `tender pause` slug as positional, and `records` (no child): correct.
- **`readCommandLine` / `verbPath` / `placePositionals`**
  - Too many positionals, a value flag with no value, `--` with a dash payload, and `config shuttle` (one-word row): correct.
  - `--json` or `-h` given as a word, or as a flag's value, before `--`: shows help instead of judging the request. **Finding 3.**
  - An undeclared flag with no `=` followed by a word: the next word becomes a positional and is misreported. **Finding 2.**
- **`run` / `showHelp`**
  - Inside a tent: refused. A judge error and a runner error go through `output.Err`. A child exit is passed through: correct.
- **`Run`**
  - `LymBinary` failing: error returned.
  - A non-exit start error: error returned.
  - A child killed by a signal: `ExitCode()` is -1, which the CLI passes as the exit code (255). Acceptable.
  - The records row's error is returned as an error: correct.
- **`childDir`**
  - Task worktree versus prime: correct.
- **`cappedBuffer.Write` / `bytes`**
  - A write exactly at the cap is not cut. A write past it is cut and marked. Writes after the cut have zero room, no panic: correct.
- **`ChildEnv` / `keepsEnvName`**
  - `LC_*` prefix, `LYM_STRAND_NAME` from the environment dropped and re-set to the caller: correct.
- **`judgeRecordsPath` / `recordsRootOf`**
  - `_lym/../.lym/reed.json` passes the judge, and `os.Root` then refuses the escape: correct.
  - A root named alone is refused: correct.
- **`openRecordsRoots`**
  - Anchor `.`, absent `.lym`, `.lym` as a link (caught before the subroots), and an `OpenRoot` failure (closes what it opened): correct.
- **`listRecords`**
  - Links are not followed, and only regular files are listed: correct.
- **`printRecord`**
  - A root with no files: correct.
  - A FIFO under `_lym`: blocks. **Finding 1.**
  - A file past the cap: the copy reads it whole and the buffer drops the rest. Bounded, acceptable.
- **`driveEnviron`**
  - Same hub, another hub, an unparseable name (dropped), no strand name, and an empty `runHub`: correct.
- **`spawnDetachedDrive`**
  - `ReadShortname` failing gives an empty `runHub`, which keeps the spawner's environment. A hub with no shortname cannot be a sandbox, so this is acceptable.

**Findings**

1. **MEDIUM**, class `design`, `internal/sandboxhub/records.go` `printRecord`.
   - `root.Open(rest)` opens the file before the regular-file check. A FIFO that a sandbox task's session leaves under `_lym/`, `.lym/logs/`, `.lym/loom/` or `.lym/shed/` blocks the open until a writer appears. The `records` call then hangs instead of being refused with "no regular file".
   - D6 asks for regular files only.
   - Fix: `root.Lstat(rest)` and refuse a non-regular file before opening, or open with `O_NONBLOCK` and keep the check after the open.
   - Evidence: `007-internal-sandboxhub-part2.diff` (records.go hunk), around lines 385–396 of that diff: `root.Open`, then `file.Stat`, then `IsRegular`.
2. **LOW**, class `design`, `internal/sandboxcli/cli.go` `readCommandLine`.
   - An undeclared flag given with no `=` is read as a switch, so the word after it becomes a positional.
   - Example: `lym sandbox lyt board upsert '{…}' --body-file x` fails with "more positionals than the row takes" (`errTooManyPositionals`). The judge's file-flag refusal ("names a file") and its way forward never show.
   - Fix: when a flag is undeclared, take the next non-flag word as its value, or make the positional-count check refuse only after `Judge` has seen the flags.
   - Evidence: `005-internal-sandboxcli.diff` lines 159–173 (the `!declared` branch sets value `"true"`) and lines 220–221 (`errTooManyPositionals`).
3. **LOW**, class `design`, `internal/sandboxcli/cli.go` `readCommandLine`.
   - Any word before `--` equal to `--json`, `--json=…`, `-h` or `--help` turns the whole call into help, including a flag's value or a payload.
   - Examples: `lym sandbox lyt board find -h`, `… tender pause --why --help`, and `… board list --json`. These print help and exit 0 instead of judging the request. A `board list --json` call by an agent reads as success with no board data.
   - Fix: look for help words only in the shortname and verb-path position, or only when no row was named.
   - Evidence: `005-internal-sandboxcli.diff` lines 127–141.

**Tool calls**

1. Grepped `configcli` and `configengine` for how the layer is picked when `--layer` is empty, and `fabricengine` for the worktree entry and `List`: the manifest did not cover the no-layer config write or what `List` returns.
2. Read `internal/configcli/hubwide.go:180-200` (`selectedLayer`) and `internal/fabricengine/worktreelist.go:15-70` (`List`) to confirm both.

No throwaway repository was created.
