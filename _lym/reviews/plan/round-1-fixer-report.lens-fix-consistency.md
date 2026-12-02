```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix's changes agree with the sibling cards, criteria and cross-references, and look for a twin left unchanged.

- **LOW**, `00-overview.md` Shared Decisions tier0 budget ("Card 8 0.15 s … about 2.3 s"). The figure no longer matches what Card 8 itself states. Card 8 now has four tier0 additions: the `TestDispatchSetProfiles` row and the `TestCommand_FromNonGitDirectory` row, each "adds under 0.05 s", plus the two new editor rows, "The two rows add under 0.1 s". That is up to 0.2 s, not 0.15 s. Evidence: `08-configcli-old-names.md` Tests paragraphs against the overview line.

Twins checked and found consistent:
- **Menu editor saves:** `menu` saves through `editOne` (`internal/configcli/menu.go:78`), so Card 8's check in `editOne` covers them.
- **Local-layer saves:** these go through `editLocal`, which Card 2's `ValidateLocal` refusal covers, as Card 8 says.
- **Card renumbering:** Card 7's "which Card 8 refuses" and "Card 8's `reconcileDefaultLayer`" still name the configcli card after the renumber.
- **Moved lines:** Card 9's `orchMail` assertion ("lines ending in … each opening with its old file's path") matches Card 7's new file-prefixed Moved lines.
- **Card 4 / Card 5 split:** Card 4's search scope and the Shared Decisions line both name Card 5 as owning the prose.

Throwaway repositories created: none.

Tool calls:
- grep of configcli for every editor entry point (`editOne`, `editHubWide`, `configengine.Edit`, `editLocal`). My context showed `editOne` and `editHubWide` but not whether `menu` has its own save path.
