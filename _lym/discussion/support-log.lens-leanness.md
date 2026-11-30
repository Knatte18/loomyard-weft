```yaml
lens: leanness
outcome: reported
```

Lens: leanness. I looked for content in the decision record and support log that should be moved or cut.

1. **MEDIUM — Notes for the plan writer, last bullet.** "The socket move must keep one creel daemon per hub across a deploy…" is a requirement, but it sits in the optional hints section. Plan-Write treats those notes as never a completeness requirement, so the rule can be dropped without anyone noticing.
   - Evidence: the completeness-before-leanness test says a requirement goes into Decisions or Constraints first.
   - Fix: move it into D8 as a bullet. It belongs next to the existing bullet "The socket move and the inside-test refusal land in one change". It also needs an acceptance criterion: after a deploy, only one daemon answers for the hub.

2. **LOW — Constraints and Open risks: kernel-install detail.** Two lines are about the operator upgrading the kernel, not about the design. They are already in the study, and D14 step 1 points to the study's install steps.
   - The Constraints bullet "Neve runs 7.0.0-31 with ABI 8 …; `linux-oem-26.04b`, 7.3.0-1004, is the route…".
   - The Open risks bullet about Neve's `GRUB_DEFAULT` pin.
   - Fix: keep only "ABI 9 has never run; D14 step 1 gates on the probe". Leave the route and the GRUB detail in the study, or move them to the support log.

3. **LOW — Constraints: a snapshot of today's code.** The bullet "Today `peerPID` reads `SO_PEERCRED`, every creel geometry derives…, and a machine-record entry holds only…" describes the code as it stands. It repeats `relevant.md` entries, and Plan works this out fresh.
   - Evidence: the Step 2 fence on existing-pattern research, and the discussion spec, which says the code read belongs in `relevant.md`.
   - Fix: cut it. D8 already says what changes.

4. **LOW — Scope Out and Open risks say the same thing.** Both say that replacing P7's records and its parts is the operator's step. The support log's ledger says it a third time.
   - Fix: keep the Open risks line, which is for the parent, and shorten the Scope bullet to point at it.

5. **LOW — Acceptance criteria: the paragraph before the first bullet.** It states the skip rule and the tier rule, which every test must follow, as an unbulleted paragraph.
   - Problem: the parser reads only bullets, and this is a standing rule rather than a check.
   - Fix: move it to Constraints, or to a note for the plan writer. Each bullet already names its tier.

6. **LOW — D3 and D5 repeat a fact.** D3 says "The socket exists before the launcher builds the ruleset that grants it (D5)". D5's first bullet says the supervisor's socket "exists before the launcher builds the ruleset (D3)".
   - Fix: keep it in D5 only.

7. **LOW — Goal: history.** The Goal sentence that the record replaces the old Sketch and lists what falls away is history. Scope Out and D15 carry what binds.
   - Fix: shorten it to one clause naming the replaced Sketch. The list of what fell away belongs in the support log.

Outside this lens: Auto-mode assumptions repeats the ledger's picks almost word for word. That is acceptable, since the section is required, but it could be shorter.

I made no further tool calls.
