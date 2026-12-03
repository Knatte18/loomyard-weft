# Card 26 — area-pattern

**Edit:**
- `PATTERN.md`
- `//pattern/PATTERN-child-processes.md`

**Extends:**
- `//pattern/PATTERN-config-layers.md`

**Uses:**
- `internal/pattern#TestOverview_RealFilePassesCheck`

**Intent:** The PATTERN changes the decision record declares, and D17's background changes this part owns.

`PATTERN.md`: under `## Processes and waits`, the `PATTERN-child-processes` line is replaced by its declared new text and keeps its background link, and a new `PATTERN-closed-area` line follows it with no background link.
The two whole lines, verbatim:

```markdown
- `PATTERN-child-processes` — Starting or ending a process: logged via `internal/logger`; its starter waits on it, bar a double fork's middle; a run's processes register in and end only via `internal/runproc`, orphans via `EndProcess`; lym named via `selfexec.LymBinary`; only an area supervisor subreaps. — [background](pattern/PATTERN-child-processes.md)
```

```markdown
- `PATTERN-closed-area` — Running a hub in an area: booted only via its supervisor; one Landlock ruleset per hub is its connect barrier, its socket grants derived by `areaengine` from lym geometry and the area file only it reads; a host exit only as a supervisor verb, never an area's command line.
```

Both rule texts are under `pattern.MaxEntryTextChars` (280), and the overview stays under the headroom line (it stands near 12.7 KB against 15,564 bytes, and the two lines add under 0.4 KB net).
`TestOverview_RealFilePassesCheck` reads the real file: the closed-area entry has no background file, so no orphan or broken link arises.

`pattern/PATTERN-child-processes.md`, per D17:
the Run process owner section's sentence that the relay sits under `runproc.HubOwner` gains that an area hub's relay is the supervisor's child, registers no record and ends through the `slack-relay` verb;
its `EndProcess` bullet gains `lym area stop`, which ends through it the hub's host lym processes no record names, and `lym reed attach`'s area branch, which ends through it the attach child and what it can still name in a scope it failed to stop;
it gains that a stop of an area scope, like `kill-scope`, ends only leftovers no `runproc` end verb reached;
its Reap children paragraph, which rests reaping a released process on no lym process being a child subreaper, names the area supervisor as the one subreaper and says it reaps the orphans it adopts.
(Card 10 added `EndListed` to its end verbs.)

`pattern/PATTERN-config-layers.md`'s `### Local files` gains one sentence: a hub's area file, `~/.config/lym/area-<hub key>.yaml`, lies outside every layer, is read only by `internal/areaengine` from outside the area, and no hub layer holds an area setting (D2).
`PATTERN-agent-addressing` and `PATTERN-lym-files`' creel sentence already carry the creel part's changes, and card 1 changed `PATTERN-lym-files`' Temp root.

**ImpactSummary:** One PATTERN entry line rewritten and one added; two background files gain the area's sentences; no code changes.
