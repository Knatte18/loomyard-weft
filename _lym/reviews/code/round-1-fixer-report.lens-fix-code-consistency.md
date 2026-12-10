```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix set agrees with its siblings, and rerun each set-based finding's search.

Findings whose set I left unchecked: none. I reran the searches for F2 (fabric uses and board-sync text in dobbyengine), F3 (`drivenDescribed` callers and the docs on the landing count) and F4 (docs stating when the pusher exits on a replaced binary).

1. **LOW** — `_lym/landing/summary.md`, under `## The change`, the bullet **A pusher exits once its lym binary is replaced.**
   - **Problem:** It still says `Once the binary has changed, it returns with nothing more pushed and no reason written to the push ledger.` That is the F4 claim the fix corrected in `run.go`, `runpusher/doc.go` and `PATTERN-pair-remote.md`. The change description was left out, so it now disagrees with those three places.
   - **Evidence:** `_lym/landing/summary.md:24`. The code's two-sighting rule is at `internal/selfexec/selfexec.go:105`, where `Replaced` returns true only once `changedTwice` does.
2. **LOW** — `internal/dobbyengine/doc.go`, the description rewrite section, which documents what is counted in each landing.
   - **Problem:** The F3 change has `countLandings` count no fresh landing, for the tidy as well, while the driven beams do not read. The function's doc was updated (`tidy.go`, "While the beams it drives do not read, no fresh landing is counted…"). The package doc's twin was not: it still says that dobby "records each landing into a beam Deps.DrivenBeams lists as one to describe", with no word that an unreadable list delays the count of every fresh landing, the tidy's count included.
   - **Evidence:** `internal/dobbyengine/doc.go:613-616`, against the new `tidy.go` `countLandings` branch `if driven, read = d.drivenDescribed(); !read { return nil }`.

`internal/loomcli/pusher.go:60` ("and once its lym binary is replaced on disk") gives no timing, so it does not contradict the two-read rule. Not a finding.

I created no throwaway repositories.

Tool calls:
- A grep for replaced-binary wording across `internal`, `pattern`, `cmd` and the landing summary, plus fabric and board-sync text in dobbyengine and `drivenDescribed` callers. My context held only the files the fixer read, not the rest of the repository.
- A read of the `internal/loomcli/pusher.go` help text, the `drivenDescribed` doc in `describe.go`, and the `DrivenBeams` lines in dobbyengine `doc.go`. These were sibling docs outside the fixer's reads.
