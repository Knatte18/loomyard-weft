Task: check the change set (report headline, 16-minute section, summary line, README index entry) against its surroundings.

No findings.

- **Headline (F1) against the run table.** Runs 3 and 9 are the plain-mode failures. Runs 4, 10 and 11 are the passes for the three failing tests. Run 12 is the failing counterpart of run 11. The new line agrees with both the table and "What was not covered".
- **16-minute section (F2).** It now matches run 2 (fails at once under the runner) and the unreproduced-idle note. The table's "two wait 100 s each" for run 3 still agrees with the section's first sentence.
- **Summary line (F3).** It now matches run 4 (`SHELL` alone) and run 10 (both variables). The summary's "twelve ran in all" and the report's "None of the twelve runs" both match the table's twelve run numbers.
- **README (F4).** The new entry sits in the gate section beside the other `docs/research/gate/` reports. It uses the same link style as the neighbouring trial entry.

Tool calls: none. My context already held every file in its changed form.
