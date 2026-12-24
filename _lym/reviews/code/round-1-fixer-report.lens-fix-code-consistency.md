```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix's change set against its siblings, tests, docs and cross-references.

**Sets left unchecked or only partly checked**
- F7: `internal/hibernatecli/doc.go:50` begins "The land lock probe takes the lock once and releases it at once," and I did not read what follows. It may be the twin of the reworded `landLockHeld` comment and still speak of "a landing".
- F5: I did not search for other verbs that end the hub owner's processes. The finding only concerned the anchor move.
- F9 and F10: I ran no search of their own.

**Finding**
- **LOW**, F7 (the comment rewording): `internal/battenshed/land.go:77` still reads "LandLock is the hub-level lock one landing holds for its whole body, acquired without blocking."
  It states the same thing as the four comments the fix reworded to add the action's script run, and the review's list left it out. `battenshed` hands this same lock type to the runner's waits.

For F1, F4, F5 and F8, the searches and the `docs/overview.md` action section turned up nothing else that disagrees with the fix.

**Tool calls** (seven, one over the cap of six)
1. Grep for land-lock mentions, to find F7 and F6 twins not in my context.
2. Grep for action-step references (F4), because other files were not in context.
3. Grep for anchor-wait, `land.go` and prune wording (F5, F6, F8), to find docs outside context.
4. Grep for adopt-hold and front-task hold statements and `PATTERN-dobby-runs` (F1), which I had not seen.
5. Filtered the truncated output of call 1, because only its preview was shown.
6. Grep and a span of `docs/overview.md`, to check its anchor and action text.
7. Filtered that output again for "only a landing holds" wording.
