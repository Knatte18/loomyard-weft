```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function or branch the diff adds or changes with one concrete case.

**Functions and branches checked**

- `discussionparser.RecordedRulings`:
  - An empty path, a missing record and a record with no `## Rulings` section each return no rulings and no error. Correct.
  - A malformed marker set returns an error prefixed with the path. Correct.
  - Another read error, such as a permission error, comes back unwrapped, but `os.ReadFile` already names the path. Correct.
  - A block with a follow-up line gives text of 2 lines joined by `\n`. Correct.
  - CRLF lines keep the `\r` in `Text`, and both digest sites see the same `\r`, so the digests agree. Correct.
- `rulingDigest` and `rulingDigests`:
  - A record with 1 ruling gives 1 digest.
  - A parse error is wrapped and returns nil, so `recordRoundStart` logs it and stores no digests. Correct.
- `recordRoundStart`:
  - On a new record, `RulingDigests` is filled. Correct.
  - A record that already exists, including one written before this change, is kept without `ruling_digests`, so the next round lists every ruling. This over-informs and the summary says so. Correct.
  - A failed digest read stores nil, with the same over-inform effect. Correct.
- `rulingsSincePreviousSnapshot`:
  - `recorded` holds R1 and the record holds R1 and R2: it returns R2. Correct.
  - `recorded` is nil: it returns every ruling. Correct.
  - A ruling rewritten with the same id but a new call or date gets a new digest and is listed again. A replay with identical text is not listed again. Correct.
  - A read error returns an error, so `BuildRoundContext` errors and `roundProfile` logs it and runs a full review. That is consistent with how added entries behave. Correct.
- `BuildRoundContext`: `Rulings` is threaded into the context. Correct.
- `priorFindingsBlock` with `Rulings` set:
  - The rulings are listed after the entries and the amendment text.
  - Each ruling text already starts with `- `, and its follow-up line keeps its 2-space indent. Correct.
- `writePriorFinding` with `rulingsListed`:
  - An in-scope finding gets the narrowing mark only when a ruling is listed. Correct as written.
  - A held finding that is not in scope gets no mark. The block's closing line still says a ruling wins, so the round check conflicts with that line (Finding 1).
- The "ruling wins over an earlier call" line, when the ruling predates the in-scope call within the window: wrong (Finding 2).

**Findings**

1. MEDIUM, design, `internal/burlerengine/prompt.go:574-580` (the closing "A ruling wins over an earlier call…" line). It applies to every finding, held-but-not-in-scope ones too.
   - Case: round N-1 routed D3, which was not ruled in scope, and the parent recorded `decision rule --finding D3 --call "keep the guard"`.
   - Round N's block lists the ruling and says it wins, so the reviewer resolves D3 or carries it under a non-decision class.
   - `roundcheck.go:224` refuses resolving a held, not-in-scope finding unless the answer quotes an added-entry title, and a ruling is no added entry. `roundcheck.go:278` refuses a class change on it.
   - Result: the prompt leads the reviewer into a refused review and a spent attempt, and the only accepted outcome, keeping D3 open as a decision, contradicts "a ruling wins".
   - Evidence: `internal/burlerengine/roundcheck.go:224-227`, `:278-280`; `prompt.go:580`.
2. LOW, design, `internal/burlerengine/prompt.go:445-446` (`narrowedByRulingMark`) and `:580`. The window is "since round N-1 started" and has no order against the in-scope call.
   - Case: during round N-1's fix the parent rules on D2, "leave the origin read unbuilt". After the round, it changes its mind and runs `circling continue --in-scope D2`.
   - Round N still lists the earlier ruling, marks D2 "narrowed by any ruling listed below", and says the ruling wins over an "earlier call".
   - Here the in-scope call is the later one, so the reviewer drops work the parent's latest call asks for.
   - The round context carries no time for the circling decision, so the reviewer cannot tell which call came first.
   - Evidence: `internal/shedadapters/roundcontext.go:191,280-288` (the window is by snapshot digest only); `prompt.go:580`.

No tool calls were made. No throwaway repository was created.
