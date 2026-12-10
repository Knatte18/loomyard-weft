```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal lens: I challenged the reviewer's F3 proposal, which the fixer carried out as written.

**[MEDIUM]** In D1, the inserted remedy "a flow above 6 s alone for its template build shrinks its registration instead of splitting" names a step that often cannot be carried out, and it contradicts D4.
- **D4's rule:** D4 says "Each flow copies a registered run template that holds every run its steps land, … and adds no run through fabric while it runs" (decision-record.md, D4).
- **The case:** the batch flow needs a template that holds the three chained runs, the conflicting member and the moved parent's state. Say its build alone takes more than 6 s. Shrinking the registration then means dropping runs that its steps land, which D4 forbids, or adding them while the flow runs, which D4 also forbids.
- **The only remedy that keeps D4 and D7's "as few registrations as its flows' distinct start states need":** split the flow into parallel flows, each over a smaller registration of its own whose start state holds only that flow's runs.
- **What the text should say:** the remedy should be "splits into flows over registrations of their own, each holding only its steps' runs". "Instead of splitting" rules out exactly that remedy, so the text should not set shrinking against splitting.

**[LOW]** The new D6 sentence says a test's `--- PASS` line holds "the build of every template it is the first to copy". That understates what the line carries, in two ways:
- **Waiting on another test's build:** `templateFor` holds `slot.mu` for the whole build (internal/hubforge/template.go:160-176). A parallel copier of the same registration that arrives while another test is still building waits on that lock. The wait lands on its own line, even though it is not the first copier.
- **The shared bare template:** the first build of any template in the binary also runs `buildBareTemplate`, which builds the shared bare template once per binary (internal/hubforge/hub.go:101-104, `bareTemplateOnce.Do`). So in a `-run` alone call, the flow's line also holds the bare template's build.
- **Why it matters:** D1's "alone figure still holds its registration's build" understates this in the same way. A plan that budgets only the registration's build can still exceed 6 s.

No throwaway repositories created.

Tool calls:
- grep of `buildBareTemplate` in internal/hubforge, to see whether a registration's first build also carries the per-binary bare build. My context held only template.go, not hub.go.
