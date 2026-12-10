<!-- This is the darn writer prompt's passage on the sealed drift expectation.
     darnengine.DarnTable renders it, led by a blank line, only for a run that sealed an expectation before the writer starts.
     It declares no marker and must stay marker-free.
lym-stencil: sha256=58abaee2fb864d55d1f411bd30ad52895ff4a760ec6ead841c7b9ea4a075cac5 build=7606aaea27eab677c68026086de24dc7512ad543 time=2026-12-10T07:49:16Z -->

## The sealed expectation

The changes the task is expected to make to the captured behavior are sealed in `_lym/drift/expected.yaml` before you start.
Read it to see which captured values may change; you never edit it.
The `drift` gate entry checks after each turn that every changed value of the capture is covered by the expectation, and fails naming each value outside it.
Fix such a value in the code yourself.
When the change is intended, leave it: only the run's parent amends the expectation, at the Stuck that follows.
`lym drift check` runs the same check on demand.
