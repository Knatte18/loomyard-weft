---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/reportengine/digest.go:17
    summary: "The digest declares the operator post marker and the four wait phrases as new literals, though `slackengine.SevereHaltPrefix` already declares the severe-halt form, breaking PATTERN-code-conventions' named-constants rule"
    fix: "In internal/slackengine/severemention.go (package slackengine), declare exported constants for the operator marker `[operator] ` and the four wait phrases `severe halt`, `held`, `merge ready` and `split ready`, and rewrite `SevereHaltPrefix` as the marker plus the severe-halt phrase plus a space, so its value stays `[operator] severe halt `. In internal/reportengine/digest.go, delete `operatorPostMarker` and the literal slice behind `operatorWaits`, and build `operatorWaits` from those slackengine constants. Add `github.com/Knatte18/loomyard/internal/slackengine` to `allowedImports` in internal/reportengine/seam_enforcement_test.go. slackengine's dependency list does not hold reportengine, so the import makes no cycle. Unverified: the parallel writer task keeps its own unexported copy of the phrases in internal/creelengine/slackpost.go, which this change cannot reach."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/reportengine/digest.go:124
    summary: "A held, merge-ready or split-ready post never shows as a wait. The post forms put a colon after the slug (`[operator] held <slug>:`), and the slack-post writer stores that word, colon included, as the event's slug. That slug matches no board entry, so the post lands in a title-less group as not open and counts under Other."
    fix: "In internal/reportengine/digest.go, have `operatorWait` also return the slug the post names: the first word after the wait phrase, with a trailing `:` trimmed. In `ComputeDigest`'s event loop, when the event is a `hubevents.KindSlackPost`, `operatorWait` finds a wait, and the event's slug is not in `bySlug`, file the event under the slug the post names. In TestComputeDigest, give the beta merge-ready post event `Entry: hubevents.Entry{Slug: \"beta:\"}` and the text `[operator] merge ready beta: the pull request`, so the fixture carries what the writer records. Unverified: the writer task's `openingSlug` in internal/creelengine/slackpost.go on branch hub-event-writers may trim the colon before it lands, and the fix holds either way."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/reportengine/digest.go:124
    summary: "After a rename, an entry's earlier events carry its old slug and its handle. ComputeDigest uses `slugOfHandle` only when the event names no slug, so one entry splits into a title-less old-slug group and its board group, and the old group's waits are dropped as not open although the entry is open."
    fix: "In `ComputeDigest`'s event loop in internal/reportengine/digest.go, resolve the slug this way: when `event.Entry.Slug` is empty or not in `bySlug`, and `slugOfHandle[event.Entry.Handle]` is set, use the board's slug. Then compute `open` from that slug. Add one event to TestComputeDigest's fixture: handle T1 and a slug alpha no longer holds, such as `alpha-old`. Assert that it lands in the alpha group."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/reportengine/digest.go:100
    summary: "For an entry no longer on the board, the group's Handle comes from whichever event the span holds first. A dobby event, which carries a slug alone, leaves the handle empty even when a later board-write names it, so the heading depends on event order."
    fix: "In the `group` closure of `ComputeDigest` in internal/reportengine/digest.go, add a `handle` argument path. When the group already exists with an empty `Handle` and the call carries a non-empty handle, set `existing.Handle = handle` before returning it."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/reportengine/digest.go:77
    summary: "BoardTasks inherits boardTasksAt's tolerance: a board at the tip that does not parse reads as no entries, with no error. The digest then shows no runs and drops every wait as not open, and gives the operator no sign why."
    fix: "In `BoardTasks` in internal/reportengine/digest.go, read the board file at `src.BoardTip` through `src.Board.FileAtRevision(src.BoardTip, boardengine.BoardFileRel())` and parse it with `boardengine.ParseBoardTasks`. Return a parse error wrapped as `reportengine: read the board at <tip>: %w`. Keep the absent-file case, `gitrepo.ErrPathNotAtRevision`, as no entries."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/reportengine/digestmarkdown.go:38
    summary: "writeDigestGroup writes an event's What and Why into a list item unchanged. A why holding a newline, such as an intake close reason quoting an outsider's issue, ends the bullet, and a line opening with `#` renders as a heading."
    fix: "In internal/reportengine/digestmarkdown.go, pass every What and Why that `writeDigestGroup` prints through one helper. It replaces each run of line breaks (`\\r`, `\\n`) with a single space, using `strings.Join(strings.Fields(...), \" \")` only where collapsing inner spaces is acceptable, or else a `strings.NewReplacer`."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:936
    summary: "The report module's line in the module list still names only the convergence, timing, cost, raddle, replies and fixers reports and their usage forms, and omits the new digest verb"
    fix: "In docs/overview.md's `**report**` module bullet, change `convergence, timing, cost, raddle, replies and fixers reports` to `convergence, timing, cost, raddle, replies, fixers and digest reports`. Then add `` `lym report digest [--since <time|duration>] [--format json|markdown]` `` to the usage list before `prime only`. Add one sentence after the cost sentence: the digest summarizes a span of the hub's event record grouped by entry."
---

### [BLOCKING] Operator post marker and wait phrases repeated as new literals

**Location:** `internal/reportengine/digest.go:17`

**Issue:** `operatorPostMarker = "[operator] "` and `operatorWaits = {"severe halt", "held", "merge ready", "split ready"}` restate a post form the repository already declares. `slackengine.SevereHaltPrefix` at `internal/slackengine/severemention.go:15` is `"[operator] severe halt "`, and `slackcli.operatorMarker` repeats the marker. PATTERN-code-conventions' "Named constants" rule says a name that can go stale is declared once and referenced everywhere. Its debt clause says a change never adds another repeated literal. If a post form is reworded, the digest's waiting part goes silently empty.

### [MEDIUM] Held, merge-ready and split-ready waits never attach to their entry

**Location:** `internal/reportengine/digest.go:124`

**Issue:** The orch role contract posts `[operator] held <slug>:`, `[operator] split ready <slug>:` and `[operator] merge ready <slug>:` (`contracts/orchrole/role-autonomy.md:147,173,184`). On the hub-event-writers branch, `openingSlug` in `internal/creelengine/slackpost.go` splits the body with `strings.Fields` and returns the word after the phrase, so the stored slug is `<slug>:`. ComputeDigest prefers the event's slug, so it creates a group for `<slug>:` with no title. It sets `open` to false, and `add` counts the post under Other. Only the severe-halt form, `severe halt <slug> <key>:`, yields a clean slug. D10 asks for three of the four operator waits, and they never show. TestComputeDigest sets each post's entry by hand, so it never meets the stored form.

### [MEDIUM] A renamed entry splits into two groups and loses its waits

**Location:** `internal/reportengine/digest.go:124`

**Issue:** A board write records `renamed X to Y` (`internal/boardengine/events.go:140-141`). Every event before it carries the handle and the old slug. ComputeDigest consults `slugOfHandle` only when the event's slug is empty. So the old-slug events form a title-less group of their own, beside the entry's board group. They also count as not open, because the old slug is not in `bySlug`. One entry shows twice, and a wait posted before the rename is dropped while the entry is still open.

### [LOW] An off-board group's handle depends on event order

**Location:** `internal/reportengine/digest.go:100`

**Issue:** The `group` closure sets `Handle` only when it creates the group. The dobby records events with a slug alone (`Entry{Slug: slug}` in the writer branch's `dobbyengine/events.go`). So for an entry no longer on the board, a span that opens with a dobby event shows no handle, even when a later board write names it.

### [LOW] An unparseable board reads as an empty one

**Location:** `internal/reportengine/digest.go:77`

**Issue:** `BoardTasks` returns `boardTasksAt`, which returns `nil, nil` when `ParseBoardTasks` fails (`internal/reportengine/boardhistory.go:138-141`). That tolerance suits a walk over history, where a broken old commit can be skipped. The digest, though, depends on the current board for its runs and for which waits are open. A broken board then prints a digest with no runs and no waits, and says nothing about why.

### [LOW] Multi-line event text breaks the markdown list

**Location:** `internal/reportengine/digestmarkdown.go:38`

**Issue:** `writeDigestGroup` prints `event.What` and `event.Why` inside `- …` list items unchanged. An intake close's why is free text from an issue, per the record's constraint, and may hold newlines. The text after the first newline leaves the list item, and a line that opens with `#` becomes a heading in the operator's summary.

### [LOW] docs/overview.md's report module line omits digest

**Location:** `docs/overview.md:936`

**Issue:** The diff updated the package tree lines at 331-332, but the `**report**` module bullet still lists six reports and their usage forms, without `lym report digest`.

## Rejected

- code-scope's LOW on the JSON default of `--format`: every report verb defaults to `json` (`internal/reportcli/cli.go:164`), the entry names no output form, and the JSON envelope is the same summary. The change description records the choice.
- code-affected-set's LOW on `internal/reportengine/doc.go` and `internal/reportcli/doc.go` wording: the new `# Digest` section names `hubevents.ReadSpan` as its source, and `reportcli/doc.go` says the verb reads the event record from the Bolt checkout. The verb still hands geometry to `reportengine.Open`. "The JSON envelope is the Report itself" was already inexact for the timing, cost and fixers envelopes, so this diff does not make it newly wrong.

## Notes on the focus directives

- Switch order in `add`: a landing, halt or severe-post event goes to its own part whether or not it carries a why. A settle, a triage or any other event with a why is filed as a choice. A slack-post with a why would be a choice, not a wait, but the slack-post writer sets no why. A severe-post shows under halted, and the matching slack-post shows as a wait, which is what D10 asks for. No waiting, landed or halted event is dropped other than the defects above.
- Open on the board: an entry counts as open when the board holds it and its status is not `done`. That matches the board's status vocabulary: a run status, `done`, or a hand-set word. A removed entry counts as closed. Keeping the latest post per wait and entry keeps the newest post of a repeated wait. An earlier, superseded severe halt of the same run still counts under Other. No distinct wait kind is hidden.
- `digestRun` reads each runfsm state, every one a single word, and the producer through `RunStatusProducer`, which also drops a shown detail. Every run status shape the board writes yields its state and row.
- CLI failure paths: an absent record reads as empty, and the digest says the record holds no event. A trimmed record's `Start` is its earliest kept line, so the predates note holds for both a trimmed record and a young one. The board is read at the Bolt branch's tip and the record from the Bolt checkout's file. Each append commits the file, so the two agree in practice.
- The kind block in `internal/hubevents/event.go` matches `.scratch/hub-event-kinds.md` and the hub-event-writers branch's block line for line. It sits after the `KindReplayRefused` block and before `ActorOperator`, with one blank line on each side.
- Change description and Merge danger: the claims in `_lym/landing/summary.md` match the diff. `two-way` holds, since the diff changes no record or board format, config meaning or data, and pushes nothing. The blast radius `report` covers a new read-only verb and constants no code reads yet.
