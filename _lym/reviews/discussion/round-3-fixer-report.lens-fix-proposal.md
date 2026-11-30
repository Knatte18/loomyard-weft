```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal. I challenged each proposal the fixer carried out (F7 to F12) by building a concrete case where it goes wrong.

**Findings:**

1. **MEDIUM**: the F7 change to D5 and to Scope Out, which widens the chase to batten runs "whose batten status is `blocked` or `failed`".
   - **Summary:** a batten run whose status is `awaiting` is still outside every chase. Such a run handed off and waits on an answer. So a halt at a batten row that the arbiter refuses, relayed and handed back with no stamp, stays silent. That is the same gap F7 raised, and it misses the Goal's "no run stalls silently".
   - **Evidence:** `internal/dobbyengine/passes.go:24-28` defines `runStateAwaiting` ("a run that handed off and waits on an answer") as distinct from `failed` and `blocked`. `severeHalts` treats only `running` as driven (`internal/dobbyengine/severe.go:182`). D5 counts the pair's "awaiting escalation the arbiter does not admit … which the drive hands back" as a D5 halt, but the batten paragraph does not.

2. **MEDIUM**: the F9 change to D15 ("The intake record notes … whether any issue or comment of its listing has such an author; when it does, every write from the intake strand marks the entry it changes").
   - **Summary:** one outsider issue whose import keeps failing marks every later intake note. Under `full`, every token-authored bug note filed beside it is left for the operator for as long as that issue stays open, so triage stops working.
   - **Case:**
     1. An outsider's issue fails to import and stays open.
     2. A token-authored issue opens.
     3. D11 starts an agent, since not all listed issues are in the failed set. The failed issue is in its listing.
     4. The intake record notes an outsider author.
     5. The note the agent files for the token issue is marked.
     6. D13 leaves it for the operator, and D14 never promotes it.
     
     The same repeats on every interval until the outsider issue closes.
   - **Evidence:** D11 says "a listing whose open issues are all in that set starts no agent". So a mixed listing still carries the failed outsider issue. D13 lists a marked note as left, and D14 "promotes no note that carries D15's provenance mark".

3. **MEDIUM**: the F9 mark against the F10 allowlist, both in D15.
   - **Summary:** the two rules contradict each other. When the listing holds an outsider author, an intake-strand labels addition also writes `outsider_text`. The allowlist only admits "an upsert that adds labels to an existing entry and changes nothing else", so a literal reading refuses the write the mark rule requires.
   - **Evidence:** in D15 the allowlist bullet reads "an upsert that adds labels to an existing entry and changes nothing else". The next paragraph reads "every write from the intake strand marks the entry it changes". The D15 acceptance row "from the intake strand of a listing holding such an author a new note and a labels addition mark their entry" needs both to pass.
   - **Note:** the allowlist should name the provenance mark as part of an allowed write's net change.

**Calls made:**
- Read `internal/dobbyengine/passes.go`, the run-state constants and `drivable`. My context lacked the batten status states beyond `running` and `paused`.
- Grepped `internal/boardcli/intake.go` and `internal/boardengine` for intake close. My context lacked whether close writes the board. It does not, so the allowlist needs no close entry.
