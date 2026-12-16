```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness review of the code the diff changes.

**List: function or branch, case run, verdict**

1. `proc.PIDNamespace` (Linux), normal read: the link gives `pid:[4026531836]`, so it returns that name and true. Correct; it matches the `pidDomain` tail in the live registry files.
2. `proc.PIDNamespace` (Linux), `Readlink` fails: returns `""` and false. Correct.
3. `proc.PIDNamespace` (Windows): returns `""` and false. Correct.
4. `registryEntry.PIDDomain` decode:
   - Key absent or null gives `""`, so the entry is treated as local, as before. Correct.
   - A non-string value makes the whole entry a `DecodeErr`, which reads unproven. Correct for liveness. Every live entry I saw holds a string.
5. `writtenInOtherPIDNamespace`:
   - Empty `PIDDomain`: false. Correct, as documented.
   - `linux:bfae…:pid:[4026531836]` against the own name `pid:[4026531836]`: false. Correct.
   - `…:pid:[4026532970]` against the same own name: true. Correct.
   - Non-empty domain and empty `ownNamespace`: false, so a foreign entry counts as local. **Not correct, see finding 1.**
   - Own inode under another machine id: false, the same reading as before the diff. Not a regression.
   - Leftover entry whose inode was later reused by the reader's namespace: the pid is gone, so dead (true), or its start time differs, so unproven. Correct.
6. `processLiveness`, new branch:
   - Foreign entry alone, pid gone or alive here: unproven. Correct.
   - Foreign entry beside a dead local entry, in either order: `sawDoubt` is set, so unproven. Correct.
   - Foreign entry beside a live local entry with a matching start time, in either order: alive. Correct.
   - Foreign entry of another session: the session id filter runs first, so it adds no doubt. Correct.
   - No registries: unproven. Correct.
7. `processLiveness`, discarded bool of `PIDNamespace`: the failure reaches the helper only as `""`. See finding 1.
8. `TestProcessLiveness_PIDNamespace`: without the fix the first row reads dead and the second alive, so both would fail. The own-namespace rows hold with or without the fix. Correct.

**Findings**

1. **LOW, design**, `internal/shuttleengine/claudeengine/prober.go:80`
   - **Summary:** when the reader's own namespace cannot be read, an entry that names a namespace is still looked up as local, so a live confined session can again read dead.
   - **Case:** on Linux, `/proc/self/ns/pid` is unreadable, and the entry is `{"pid":23,"pidDomain":"linux:…:pid:[4026532970]"}`. `ownNamespace` is `""`, the helper returns false, `alive(23)` is false, and the result is `LivenessDead`.
   - **Contract broken:** "Dead needs positive evidence that the session's process is gone; every doubt reads unproven." (`internal/shuttleengine/sessionsignal.go:112`).
   - **Evidence:** `prober.go:40` discards the bool, `prober.go:81` has the `ownNamespace != ""` condition, and `proc_linux.go:72-75` is the failing read.
   - **Reach:** rare, since it needs an unreadable `/proc`. The doc comment states the fallback openly, hence LOW.
   - **Fix:** on a failed read, treat an entry with a `linux:` domain as doubt. Windows entries then keep their present reading.

Tool calls: none. Throwaway repositories: none.
