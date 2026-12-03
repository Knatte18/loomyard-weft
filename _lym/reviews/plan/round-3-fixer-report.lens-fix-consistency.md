```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix's changes agree with the cards, decisions and cross-references around them (fix-consistency lens).

1. **LOW**: `_lym/plan/00-overview.md` `### Decision: tests`, the creel clause: "that another hub's outbound worker reaches only for an area hub no registry entry lists yet"
   - **Summary:** The overview names one reaching input, but the rewritten card 18 names two, so the overview's "only" contradicts its twin.
   - **Evidence:** Card 18's rewritten line says `hubDirectory.Geometry` answers a derived socket and `Startable` answers true "for an area hub no area-registry entry lists yet … and when the records cannot be opened, so the refusal is reached there". The code agrees: `internal/creelcli/hubdirectory.go:143-144` makes `Startable` return true while `registryErr` is set.

2. **LOW**: `_lym/plan/18-spawn-site-refusals.md:20`: "`spawnDaemon`'s refusal is reached from outside the area only by the input named below"
   - **Summary:** The line says "the input", singular, but the line it points to names two inputs: an area hub no registry entry lists yet, and records that cannot be opened.
   - **Evidence:** The rewritten line 23 of the same card.

Checked and consistent:
- Card 18 now calls a refusal that a run's on-disk state can reach something with "no reaching test". `contracts/specs/refusal-spec.md:46-48` allows that: a refusal with no reaching test is never a blocking finding, and its own test is needed only when it broke before or guards something critical.
- The "fail-loud wiring guard" label now stays on dobby alone, in card 18:18 and overview:88.
- Card 22:82 says the inbox lies in the area state directory, which matches card 22:70, where the inbox sits under `&lt;area state dir&gt;/relay/`.
- `wakeLoop.watch` is under card 22's Edit list and `areaengine#OpenBeneath` under its Uses.
- No other plan file mentions the watch's directory or the outbound worker's geometry.

Throwaway repositories created: none.

Tool calls:
- grep of `_lym/plan/` for `spawnDaemon`, the registry-only geometry, `wakeLoop.watch` and `MkdirAll`: my context held only the cards and the overview excerpt, not every plan file.
- grep of the overview and cards 17 and 23 for `Startable`, the outbound worker, the watch and the refusal-spec terms: to find twins of the changed text in files I had not read.
- Located `refusal-spec.md` and grepped it for its rules on wiring guards and reaching tests: the spec was not in my context.
- Read `contracts/specs/refusal-spec.md:25-59`: to check its class table and reaching-test rules against card 18's new "reached … takes no reaching test".
