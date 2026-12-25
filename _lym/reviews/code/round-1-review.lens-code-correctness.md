```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness review of `120dc8ecb..HEAD`. I traced the code by reading it and ran nothing.

**Cases run**

| Function or branch | Case | Result |
|---|---|---|
| `readAutonomyState` | empty slug; the prime's own name; no place sets a level (`TemplateSource`); a place with an empty `Name` | correct, `From` is the prime |
| `readAutonomyState` | beam's own file; level held by a plain project above | correct, `From` names that place |
| `readAutonomyState` | `PrimeWithoutGit`, chain or lookup fails | correct: level off, `Read` false, `From` empty, and the refusal only on `ErrInvalid` |
| `AutonomyState.Inherited` | empty `From` | false, which callers must read together with `Read`; `InheritAutonomy` does not (finding 1) |
| `SetAutonomy` | level only inherited; level already own; prime on the template default | correct: writes, no write, no write |
| `SetAutonomy` | local override wins; child fails; read-back fails | correct, each is an error |
| `InheritAutonomy` | prime; already inherited; own tracked level; local override | correct |
| `InheritAutonomy` | own tracked value invalid | correct, `OwnSettingFile` still names the file and the unset runs |
| `InheritAutonomy` | own tracked level set, level above unreadable | correct: the key is removed and the read-back error says so |
| `InheritAutonomy` | no own file holds the key and the state is not inherited | **wrong**, finding 1 |
| `withAutonomySetLock`, `runAutonomyWrite`, `readBackAutonomy` | mkdir, lock, binary or child failure; nil `started` | correct |
| `switchAutonomy`, `switchAutonomyHere` | `inherit`, `off`, former name, unknown value, directory that is no worktree | correct |
| `autonomyViewOf` | unread state | correct: `read` false, `inherited` false, `from` left out |
| `autonomyStateWordsOf`, `autonomyStateLine` | prime, own, inherited, unread | correct |
| `autonomyNextValue` | prime off/on; beam own off/on; beam inherited off/on; an older binary's line | correct: on/off; on/inherit; off/off; on/off |
| `autonomyLabelFormat` | inherited or not | correct; commas and brackets are balanced in the conditional |
| `writeNewBeamSettings` | key in the tracked file; in neither file; `Unset` fails | correct, and a retry repeats safely |
| `writeNewBeamSettings` | key in both the local and the tracked file | **wrong**, finding 2 |
| `readHeader` in viewcli | unread level | correct, off as before |

**Findings**

1. **LOW, `design`, `internal/hubgeom/autonomyset.go:76` (`InheritAutonomy`)**
   - **Summary:** when no own file holds the key and the state does not read as inherited, the call still runs `--unset`, which must fail with a misleading way forward.
   - **Case:** the beam sets nothing and a place above holds an invalid value.
     - `From` is empty, so `Inherited()` is false, and `OwnSettingFile` returns `""`, which is not the local file.
     - The child then fails with "no key autonomy in the file", or because the file does not exist.
     - The bar tells the operator to run `lym config beam --unset autonomy`, the command that just failed. The real cause, the unreadable level above, is never named.
   - **Reach:** narrow. The bar draws no toggle for an unread level, so it takes a click on a bar not yet refreshed or a hand-run verb.
   - **Fix:** when `file == ""`, skip the write and return the `readBackAutonomy` result, whose error names the cause.
   - **Evidence:** `internal/hubgeom/autonomyset.go:65-83`, `internal/hubgeom/autonomy.go` (`Inherited` and `unread`), `internal/configengine/set.go:118-140` (`Unset`), `internal/yamlengine/layers.go:484-486`.

2. **LOW, `design`, `internal/loomcli/pawlwiring.go:286-294` (`writeNewBeamSettings`)**
   - **Summary:** a forked tracked `autonomy` survives the first mark when the pair's local file also holds the key.
   - **Case:** the tracked file forked with `autonomy: on` and the local file holds `autonomy: off`.
     - `OwnSettingFile` returns the local path, so `file == worktreeFile` is false and the tracked key is not dropped.
     - Once the operator unsets the local override, the command the toggle's own error names, the beam reads the parent's forked `on` as its own level instead of inheriting.
   - **Reach:** narrow. The local file is untracked and does not fork, so someone must set the level locally before the first mark. The account keys already behaved this way.
   - **Fix:** look for the key in the tracked file itself, not in the file that decides it.
   - **Evidence:** `internal/loomcli/pawlwiring.go:286-294`, `internal/dobbyengine/tasksetting.go:213-225`.

**Tool calls:** none. No throwaway repository was created.
