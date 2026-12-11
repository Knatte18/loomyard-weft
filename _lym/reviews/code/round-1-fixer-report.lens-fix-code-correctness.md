Task: check the correctness of the code the F1 fix added (`repinSessionLineCountsLocked` and its call in `repinStaleBindingsLocked`) and of its new test.

**LOW** `internal/reedengine/bindings.go`, `repinSessionLineCountsLocked`: the filter `!ok || status == lineCount || status == "on" || status == "off"` pins any other value, including an empty one, but the doc comment says it acts only on a session "pinned to another number of status lines".
- Concrete input: a listing of `\tmain\n\tother\n`. This is what a server gives when `#{status}` does not expand, as psmux might; I could not confirm that.
- Step by step: `Cut` gives `status == ""` and `ok == true`, so `set-option -t =main: status 4` is sent, and the same for every other session. This includes sessions no build ever gave a multi-line bar, which goes against the stated rule.
- On tmux, `#{status}` always expands to a choice name (`off`, `on`, `2` to `5`), so the gap only shows on a server where the format is empty.
- Fix: act only on a value that parses as an integer, by checking `strconv.Atoi(status)` succeeds and the result is not `len(statusFormats)`. That makes the code match its doc comment.

Other inputs I traced held up:
- **Failed listing:** it logs a Warn and returns; `pinBindingsLocked` still runs after it.
- **No server up:** the stamp read before it already returns early.
- **Unscripted fake:** the fake answers `""`, so `Split` gives `[""]`, `Cut` gives `ok=false`, and nothing is pinned. This matches `FailedFormatRepinIsNonFatal`, which passed in the gate.
- **Failed pin:** it logs a Warn and the loop goes on to the next session.
- **Session name with spaces or quotes:** `=<name>:` is the same target form the integration test already uses with `sp ace's #1`.
- **Callers:** `repinStaleBindingsLocked` is called only from the op lock. Its signature did not change.
- **Tier 2 tests:** they run a test binary with no VCS stamp, so the re-pin returns at `e.build.Revision == ""` and real-tmux tests are not affected.
- **New subtest:** the fixer's red-check showed it fails with the call removed (`status line count pins = []`).

Tool calls:
- Read `bindings_integration_test.go` lines 415–460 and grepped the integration tests for `withOpLock`/re-pin use and psmux mentions, to check whether a tier 2 test drives the stale re-pin. My context did not have the integration tests.
- Read `bindings.go` lines 270–300 to see the function as committed after the fixer's later comment edits. My context showed it only as a series of edits.

I created no throwaway repository.
