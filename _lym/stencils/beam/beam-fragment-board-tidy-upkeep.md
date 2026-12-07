<!-- This is the board-tidy prompt's upkeep step for the prime's agent, whose worktree is on the main branch.
     internal/dobbyengine's TidyPrompt fills upkeep_call, the agent's call of the upkeep gate key rendered from the hub's gate config,
     and puts the step in the board-tidy stencil's upkeep marker.
lym-stencil: sha256=2ffb186b97825772e1fa263db039e8bcceaf0b6c8e63f8c428409bb9df6b4125 build=201c69ff8cee9e40f8b56e2abf17e18ddf07c345 time=2026-12-07T19:22:56Z -->

3. Run the upkeep checks, the tests that need not stop a task, on this worktree:
   `{{.upkeep_call}}`.
   When the call answers `done: false`, run the same command again in a turn that does nothing else.
   A result whose stderr says the tree changed since the run started, is for the earlier tree, so run the same command again for the current one.
   A line naming tests skipped for a program or host capability the farm lacks is no failure of its own, whatever it advises:
   do not run the call again with another `--host`, and file no note for it but the one a bullet below may ask for.
   File a board note for each failure it reports, through `lym board upsert` with `kind` `note`, after you search the board with `lym board find`:
   a failure that an open note already names gets no second note.
   - A test that names dead code, such as a production function no `main` reaches, gets one note per function it names.
     The note names the function, its file and the test, and asks for the function's removal or its first caller.
     Its type label is `enhancement`, never `bug`: removing dead code fixes no fault.
   - Any other failing test gets one `bug` note naming the test and the first lines of its failure.
   - A run that failed because its tests skipped for a program the farm run carries gets one `bug` note holding the line that says the run fails.
   - A call refused because no test is marked for it has nothing to check and gets no note.
     Any other refused call ran no check, and gets one `bug` note holding the refusal.
   Pick each note's labels with `lym board labels`.
