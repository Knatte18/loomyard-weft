```yaml
lens: fix-claims
outcome: reported
```

Task: check that each claim the fix added or rewrote holds against the code at HEAD (fix-claims lens).

1. **MEDIUM**, in `_lym/plan/00-overview.md`, `### Decision: tests`, the rewritten clause "a guard behind `hubDirectory.Startable` that another hub's outbound worker reaches only for an area hub no registry entry lists yet".
   - **Summary:** the clause says the worker reaches the refusal only for a hub no registry entry lists. The code also lets it reach the refusal when the registry cannot be opened. Card 18's rewritten line 22 names both cases, so the overview and the card disagree.
   - **Evidence:** when `registryErr != nil`, `hubDirectory.recorded` returns not-found with no error (`internal/creelcli/hubdirectory.go:99-100`). `Geometry` then derives the socket (`:122-123`), and `Startable` returns true (`:143-144`). `outboundWorker.attempt` builds the spawn whenever `Startable` is true (`internal/creelengine/outbound.go:338-345`).

2. **LOW**, in `_lym/plan/18-spawn-site-refusals.md:20`, "reached from outside the area only by the input named below".
   - **Summary:** the text below names two inputs: an area hub that no entry lists, and records that cannot be opened. "The input", in the singular, reads as if there were one.
   - **Evidence:** card 18 line 22 says "...for an area hub no area-registry entry lists yet ... and when the records cannot be opened".

Claims that hold:
- `attempt` calls `hubs.Geometry` and never `hubGeometry` (`outbound.go:338`), and `spawnDaemon` is reached through `seam.spawn` (`cli.go:63`, `hubdirectory.go:133`).
- `Startable` returns false for a listed area hub (`hubdirectory.go:146-147`).
- `TestHubDirectory`'s Startable row is at `hubdirectory_test.go:176`.
- The registry entry is written at `lym area start`: card 12 uses `Records.RecordArea`, and no non-test caller of it exists yet.
- `WriteForwarding` makes the directory (`forwarding.go:56`).
- When the watch fails, `run` falls back to `diskCheck` (`relay.go:531-535`), and the inbox `MkdirAll` is at `relay.go:525`.
- The planned `OpenBeneath(root, rel string, flags int, mode uint32)` (card 5) accepts `O_RDONLY|O_DIRECTORY`.
- `fswatch.Watch` filters on `filepath.Base(raw.Name)` (`fswatch.go:88`), so a `/proc/self/fd/&lt;n&gt;` watch path still matches the forwarding file's base name. Whether inotify delivers events through that path stays unverified, as the review says.

Tool calls:
- Read `outbound.go:325-360` and grepped `RecordArea` callers, because the context did not show `attempt`'s spawn wiring.
- Grepped for `OpenBeneath`, `RecordArea` and `spawnDaemon` in the code, because the context lacked where they are defined and wired.
- Grepped the plan cards for `RecordArea` and `OpenBeneath`, because the context lacked when the entry is written and `OpenBeneath`'s signature.

I created no throwaway repositories.
