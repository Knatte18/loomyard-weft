```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff's changed functions and branches.

**List (case run, result)**

1. `statusLineCommand`, `launch.beat == ""` (operator session and `OpenLaunch`): no prefix is added and the command equals the old one. Correct.
2. `statusLineCommand`, beat set and cache standing: `touch` succeeds and reads no stdin. The payload loop drains stdin and the cached line prints with exit 0. Correct.
3. `statusLineCommand`, beat set and cache due, missing or malformed: `touch` runs, then `exec lym …` inside the `else` gets the payload unread and its own exit status. Correct.
4. `statusLineCommand`, `touch` fails because the run directory is gone: stderr is discarded, and `;` drops the status, so the `if` decides output and exit. The context's shell run of a failing touch printed only `ok`, exit 0. The removed directory is not recreated. Correct.
5. `statusLineCommand`, beat path holding an apostrophe: `shQuote` escapes it, as it does for the cache path. Correct.
6. `Claude.Prepare`, relative `runDir`: the beat uses the directory of the absolute `promptPath`, which is the same directory `ReadStrandSessionWrites` joins from its root. Correct.
7. `Claude.Prepare`, resume or relaunch into the same run directory: the path is unchanged, so the new session goes on touching the same file. Correct.
8. `ReadStrandSessionWrites`, no beat file (Codex, or a session from an older build): the stat fails and is skipped, giving the old reading. Correct.
9. `ReadStrandSessionWrites`, beat only, no events file or stamp: `found` is true at the beat's time. Correct.
10. `ReadStrandSessionWrites`, beat older than the stamp: `After` keeps the newer time. Correct.
11. `ReadStrandSessionWrites`, empty `EventsPath`: `Stat("")` fails and is skipped, and the other two files still count. Correct.
12. `ReadStrandSessionWrites`, absent root, unreadable record, or another strand's run: these branches are unchanged. Correct.
13. `DriverLive` over a beat during one long call: the age is at most about 60 s against the 90 s window, so it reads live. A tick more than 30 s late costs one probe pass. Correct.
14. `DriverLive` after the session dies: the beat ages out within 90 s, the same window the hook writes had. Correct.
15. `childDriving` with an open but idle driver: the withheld pass would reach `runningStep`, which only reports state (`internal/battenshed/innerrun.go:891-894`). No recovery is lost. Correct.
16. `strandSeenSinceNone` / `HaltQuiet`, beat newer than a `none` marker: it reads not quiet, so passes go on. Once the strand is gone, `reviveDeadDriver` rewrites the marker with a later time than the last beat, and the halt turns quiet. A live strand's start hook already gave this result before the diff. Correct.
17. `writeActivityRun` (test helper), zero `stampWritten` or `beatWritten`: that file is skipped. The map's order does not matter, since the files are independent. Correct.
18. `statusLineRows` (test), all four cache cases: each uses a fresh beat path, so the stat proves the command touched it. Correct.

**Findings**

None from this lens.

Outside my lens: `internal/shuttleengine/doc.go:290` lacks a space in `ReadStrandSessionWrites,ReadSessionStates`.

**Tool calls**

- `runningStep` and `haltedStep` in `internal/battenshed/innerrun.go`: my context held the dispatch to them but not their bodies, which decide whether a withheld pass loses work.

No throwaway repository was created.
