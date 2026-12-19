```yaml
lens: fix-affected-set
outcome: reported
```

fix-affected-set: I checked whether the changed text covers every member of each finding's set.

Unchecked findings: none. F10 is the only finding.

no findings

- F10's set is card 3's two missing-layer rows, and both now use the opaque error with no tenter wording or way-forward assertion. No other test bullet in the plan cards injects hand-written tenter output. Card 2 line 185 only matches a real tenter refusal in order to skip.
- The card 4 edit is outside the findings. Its set is the two hand-written gate configs, `TestForAgent` and `TestCodeRunConfinement`, and both now name `configengine.Set`. The tier1 bullet at line 97 already did.

Tool calls:
- One `grep` over `_lym/plan/0*.md` for the row names, missing-layer wording and gate-config writers, because my context held cards 0, 3 and 4 but not the other cards.
