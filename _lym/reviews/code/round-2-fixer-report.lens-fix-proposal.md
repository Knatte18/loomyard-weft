```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's F10 proposal that the fixer carried out as written.

No findings.

F10's proposal holds. The change rewrites the trial 7 clause in the index entry (`docs/research/README.md:320`) and in the study's preamble (`docs/research/platform/landlock-trials-2026-12.md:11-12`), so both now say the restriction closed inherited descriptors only until it was removed from lym. This matches the code the review cites:
- `restrict_linux.go`, which held `closeInheritedDescriptors`, is deleted.
- The fixer's grep of `internal/areaengine` and `internal/areacli` finds no `func Restrict` or `closeInheritedDescriptors` left.

The new wording follows the twin studies F1 already fixed, which say "were removed from lym, the confinement moving to the tenter module" (README:316 and :324). The repository-wide search below found no other file that makes the descriptor-closing claim or cites `area-restrict-hygiene`, so nothing else was left stale. `status: open` and the `open;` opening still agree with the outcome's remaining open items. The rewritten preamble lines are under 120 characters, and the README index line was already one long line.

Throwaway repositories created: none.

Tool calls:
- A grep of the worktree's `.md` and `.go` files (outside `_lym` and `.lym`) for `area-restrict-hygiene` and the descriptor-closing wording. My context held only the two files the fixer edited, so it could not show other places that make the claim.
