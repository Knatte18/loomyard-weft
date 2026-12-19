```yaml
lens: repo-invariants
outcome: reported
```

**repo-invariants: each invariant, held or broken, per card**

- **Card 1 (langtable-tent-block)**
  - Seams: held. No reflective test walks `Row`, and the parse is strict, which the `rowFile` field `tent` meets (`internal/langtable/langtable.go:721`).
  - Tier tags: held, since the card adds no new test file.
  - Docs: held. `internal/langtable/doc.go` is on the card.
  - Order: held, it stands alone.
- **Card 2 (agent-cache-policy)**
  - Seams: held. No reflective test covers `tenterSeams` or `Confinement`, so the new `home` field needs no seam row.
  - Tier tags: held.
  - Docs: broken in two places.
    - The placeholder list in `internal/shuttleengine/doc.go` lacks `agent_cache`.
    - The `PATTERN-sole-parsers` background names `ForAgent` as the only reader of a grants file's placeholders, and the new `CreateAgentCache` reads them too.
  - Order: held, after card 1.
- **Card 3 (operator-refusals)**
  - Seams: held.
  - Docs: broken. `internal/shuttleengine/doc.go` says a refused start names `lym tenter approve` as the way forward, which the required-layer branch drops. The card lists `doc.go` only under Uses.
  - Order: held, after card 2.
- **Card 4 (tent-settings)**
  - Seams: held. `TentNames` is in no reflective test.
  - Docs: broken in two places.
    - `ForAgent`'s doc says Env holds only the shell level, which stops being true, and `ForAgent` is not on card 4.
    - `internal/shuttleengine/doc.go` lists the variables the program inside tenter gets and leaves out the row's tent settings, and the card does not list that file.
  - Order: held, after cards 1, 2 and 3.
- **Card 5 (resolved-path)**
  - Seams: held. `OuterPath` is in no reflective test.
  - Docs: broken. `internal/shuttleengine/doc.go` says a session gets the shim directory ahead of its pane's own PATH, and the code-run sentence does not mention link resolution. The card lists `doc.go` only under Uses.
  - Order: at risk. The card has no After, yet it edits members and tests that cards 2 and 4 re-sign or extend.
- **Card 6 (npmrc-probe)**
  - Docs: broken, low. `PATTERN-tent-exits` lists the check start's read probes without the new npmrc probe, and `internal/shuttleengine/doc.go` does not mention the new refusal either. The card does not list those files.
  - Order: held, after card 2.
- **Card 7 (codex-agent-cache-root)**
  - Docs: held. `internal/shuttleengine/codexengine/doc.go` is on the card.
  - Order: held, after card 2.
- **Card 8 (docs-and-study)**
  - Docs: held. The preamble and the index entry change together.
  - Order: held.

**Findings**

1. **MEDIUM, consistency, card 3** (`_lym/plan/03-operator-refusals.md`): the required-layer refusal's way forward makes `internal/shuttleengine/doc.go:72-73` false, and no card edits that file for it.
   - The doc says: "A start tenter refuses fails the launch with `lym tenter approve` as the operator's way forward".
   - The card's required-layer branch drops the approval way forward, and its test row's refusal does not name `tenter approve`.
   - Card 3 lists `doc.go` under Uses only.
   - Fix: add `internal/shuttleengine/doc.go` to card 3's Edit list and word both layer refusals there.
2. **MEDIUM, consistency, card 5** (`_lym/plan/05-resolved-path.md`): `internal/shuttleengine/doc.go:208` and `:211` stop being true.
   - The doc says "A session's program also gets the lym binary's git shim directory ahead of its pane's own PATH", and "Code lym runs gets a PATH with every shim directory removed".
   - Under card 5 a launch's PATH after the shim is lym's own, with every link resolved. Only a revival keeps the pane's PATH.
   - Card 5 lists `doc.go` under Uses only.
   - Fix: put `doc.go` on card 5's Edit list and reword both sentences.
3. **MEDIUM, consistency, card 4** (`_lym/plan/04-tent-settings.md`): two doc comments become false once card 4 puts the row's tent settings in `Env`.
   - `ForAgent`'s doc at `internal/tenting/tenting.go:306` says "Its Env is never nil and holds the shell level of the program, to which a caller adds its own variables".
   - `internal/shuttleengine/doc.go:206-207` lists what the program inside tenter gets: the engine's variables, the account's and a shell level.
   - Card 4 edits `forAgent` but neither `ForAgent` nor `doc.go`.
   - Fix: add `internal/tenting#ForAgent`, or its doc, and `internal/shuttleengine/doc.go` to card 4.
4. **LOW, consistency, card 2** (`_lym/plan/02-agent-cache-policy.md`): `pattern/PATTERN-sole-parsers.md:36-37` names `internal/tenting`, "through `ForAgent`", as the only reader of a grants file's placeholders.
   - Card 2's new exported `CreateAgentCache` reads the declared placeholders too, and no card edits the background.
   - Fix: name `CreateAgentCache` in that entry, on card 2.
5. **LOW, consistency, card 2**: the placeholder list in `internal/shuttleengine/doc.go:55-64` gains no `agent_cache`.
   - The doc presents it as the placeholders lym fills ("for the placeholders the policy declares alone: …").
   - Card 2 edits `doc.go` only for the Go-cache sentences.
   - Fix: widen card 2's `doc.go` bullet to add `agent_cache`, the hub's agent cache.
6. **LOW, consistency, card 6** (`_lym/plan/06-npmrc-probe.md`): the read probes are listed in two places that card 6 does not touch.
   - `pattern/PATTERN-tent-exits.md:34` gives them as "the credential directory, the token files still at the old place and gh's `hosts.yml`".
   - The probe list in `internal/shuttleengine/doc.go:81-99` has no npmrc probe or its refusal.
   - Card 6 adds a refusal whenever a Node install's npm config is readable, and lists `doc.go` under Uses only.
   - Fix: add the npmrc probe to both texts on card 6.
7. **LOW, design, card 5**: card 5 declares no After, yet it edits members and tests that cards 2 and 4 re-sign or extend.
   - The shared members are `tentConfinement`, which card 2 re-signs, `quietTentSockets`, `TestCodeRunConfinement`'s env want, `TestTentAccount` and `TestRunner_StartsSessionsInTenter`.
   - Card 5's expected words, such as `launchVars` and `PATH` `/usr/bin` in the same env map card 4 widens, only fit once those cards' changes are in.
   - Evidence: the Edit lists of `_lym/plan/05-resolved-path.md`, `02-agent-cache-policy.md` and `04-tent-settings.md`.
   - Fix: add After `2-agent-cache-policy` and `4-tent-settings` to card 5, unless the gate already orders cards whose Edit targets overlap.

**Tool calls**

1. Grepped for reflective seam tests over `tenterSeams`, `Confinement` and struct fields. The manifest held no seam test.
2. Grepped `internal/shuttleengine/doc.go`, `internal/lymdirs/doc.go`, `internal/shuttleengine/codexengine/doc.go` and `internal/langtable/doc.go` for the behaviour the cards change. The manifest had not read the package docs.
3. Read the tenting sections of `internal/shuttleengine/doc.go`, lines 55-130 and 200-235, to quote the sentences the cards falsify.
4. Grepped `pattern/*.md` and `PATTERN.md` for tenting behaviour the cards change. The manifest had read only some backgrounds.
5. Read `pattern/PATTERN-sole-parsers.md:30-45` and checked for reflection tests over `langtable.Row` and for strict decoding. Neither was in the manifest.

I created no throwaway repository.
