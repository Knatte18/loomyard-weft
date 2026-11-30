# Card 2 — runproc-listener-role

**Create:**
- `plan:internal/runproc#RoleFarmListener` -> `const RoleFarmListener = "farm-listener"`

**Extends:**
- `internal/runproc#subjectPassSpared`

**Edit:**
- `internal/runproc/doc.go`
- `internal/runproc#EndSubject`
- `internal/runproc#TestEndSubject_EndsTheRunsThenTheSubjectAndItsDobbyLast`

**Intent:** Add the role the farm listener registers under `runproc.HubOwner`, as the Constraints ask (`PATTERN-child-processes`).
`RoleFarmListener` is the hub's `lym gate farm listen` process, which registers itself with `runproc.SelfRecord(RoleFarmListener)`.
The listener serves the whole hub, as the Slack relay does, so it joins `subjectPassSpared`:
a subject's own pass leaves it alone, and `End` of the hub owner still ends it.
The package doc's list of the hub's own roles gains it, and the sentence of `doc.go` and of `EndSubject`'s doc comment that names what a subject's own pass leaves alone, the board syncs, the detached pushes and the Slack relay, gains the farm listener.
`TestEndSubject_EndsTheRunsThenTheSubjectAndItsDobbyLast` gains a farm-listener record under the subject's own owner and asserts the subject pass spares it, as it asserts for the Slack relay.
The test keeps its tier; the row adds under 0.1 s to one tier0 run if that tier is tier0.

**ImpactSummary:** One new role constant and one spared-role list entry; only the subject end reads the list, and no existing record changes meaning.
