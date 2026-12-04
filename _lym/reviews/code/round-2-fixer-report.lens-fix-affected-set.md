```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1 change (front tasks lose the park exemption).

**Findings left unchecked:** none. F1 is the only finding.

**Coverage:** my searches found no remaining code, test, doc or contract site that states the exemption. The `NewParks`/`Of` callers in `battencli/dobbyreads.go`, `beamcli/dobbyintake.go` and `boardengine` (`park.go`, `store.go`) show no front-task special case in the lines read or matched. The only production caller of `fronttask.File` is `adoptcli/fixloop.go:291`.

**Findings:**

1. **LOW:** `Parks.Of` with the front branch removed, and the new sentence in `_lym/landing/summary.md` ("its release is refused, and it stays a draft"). A release refused by a park now reaches a path where the adopt fix loop's "try count is unchanged" claim is false.
   - `fronttask.File` runs `between`, which is `deps.FixHold(slug, tries+1)`, before `deps.Release` (`fixloop.go:291`; `fixloop.go:218` says "The adopt-fix hold is written with the try count plus one between the entry's creation and its release").
   - A release refused under a parked project therefore leaves the try count raised. The comment on `fixFilingError` (`fixloop.go:352-353`) says "files nothing more. The hold stands meanwhile, and its try count is unchanged", and its text says the fix task "was not filed".
   - By `failedEnd`'s case 4, the next failed check removes that draft and files another, spending another try until the limit in case 3.
   - The comment was already inaccurate for any release error. This change makes such an error a deterministic result of a park, repeated on every re-run while the park stands.

Tool calls:
- `git grep` for front/park/upkeep wording and `Of`/`File` callers across the repo: my context only had searches limited to a few directories. The output was too large and only a preview showed.
- `git grep` for try-count and release-failure wording in `adoptcli`, `fronttask`, contracts and plugins: not in context.
- Narrowed `git grep` for exemption sites, callers and the landing summary: needed because the first output was truncated.
- `sed` of `fixloop.go` around `failedEnd` and `fixFilingError`, plus a grep of `adoptcli/cli.go`: my context had only parts of these.

I created no throwaway repositories.
