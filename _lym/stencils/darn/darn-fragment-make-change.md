<!-- This is the head of the darn writer's Step 4 list for a run whose verify gate has no cold fixer:
     items 1 to 3, up to the measurement rule.
     The writer runs the gate itself and its subagents run none,
     bar the measurement calls of an entry whose deliverable is gate measurements,
     which the writer asks its parent for first.
     internal/darnengine's makeChangeList reads it for the writer's engine,
     joins darn-fragment-measurements and darn-fragment-docs-and-commits after it,
     fills the {{.subagent_model}} marker its Claude engine block declares from loom.subagent_model,
     then fills the result whole into darn-template-write's make_change marker.
lym-stencil: sha256=b45f8f9485917c53ff5b4e8d58a2a8e3ce79efcae33e073b0d1ea4371893432c build=47abf96d228305f5459b16602b6a8fa83878b4c5 time=2026-12-18T13:19:14Z -->

1. Edit the repository to make the change.
   Follow the existing patterns, and the PATTERN entries in this prompt.
   Each commit is one change, with its own reads, edits and gate run.
2. {{template "engine-darn-subagents"}}
   A fresh subagent sees none of this session, so each prompt names the files the subagent owns and the edits to make, and tells the subagent to run no `lym gate test`: your gate run after the commit's last edit tests its package.
   Keep in this session the work that needs the overview: the design, a change that spans packages, the commits and the change description.
   Keep here too the measurement calls of an entry whose deliverable is gate measurements, under item 3's rule for them.
3. Test with `lym gate test` after the last edit of each commit: it computes its scope from your changes.
   Commit a step once that run passes, so each commit leaves the tree green.
   Never run a raw test command or a module-wide run, bar the way forward a gate line names for a project that skipped its own tests,
   and check that such a run's summary line reports the tests.
   When the hub refuses that command, name the skipped tests to your parent, or with no parent in the change description.
   {{template "loom-fragment-external-tools"}}
