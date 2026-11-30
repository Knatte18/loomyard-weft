```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's F1 proposal as the fixer carried it out. Neither finding below is more than LOW.

1. **LOW**: the renames in `docs/research/orch-unattended-rules.md` and `docs/research/bolt-readme-settings-study.md:57`.
   - **Summary:** the proposal rewrites dated reports, against the folder's own stated convention.
   - **Evidence:** `docs/research/README.md:7` says "Each report records its own runs at a point in time and is not rewritten when the code changes." Both reports are dated 2026-11-29 and now name a level, `full`, that did not exist then. `orch-unattended-rules.md:3` still says "Read at commit `51f7afe85`".
   - **Weight:** the review says the parent ruled this in scope, so this is no reason to revert. At most the fixer-report could mention the tension. The pinned commit was already loose before this fix: the role files I searched there do not hold the level, which arrived in `46a868442`.

2. **LOW**: the bullet dropped from `_lym/landing/summary.md` under "Design decisions".
   - **Summary:** the proposal only drops the old bullet, so the change description no longer mentions `docs/research/` at all, although the change now edits three files there.
   - **Evidence:** the "Texts" bullet under "What changes" lists "the orch role and its autonomy file, … the arbiter and bouncer stencils, the shed recipe spec and the overview all name `full`", with no research documents.

I built no other breaking case. The kept filename and its link in `README.md:12` still resolve. The `unattended` uses left in the grep of `docs/research/` that I saw mean "no operator present", apart from the filename and its link.

Tool calls:
- `git grep` at `51f7afe85` over `role-autonomy.md` and `glossary.md`: my context lacked the state at the study's pinned commit.
- `git log` and `git grep` at `51f7afe85`, plus the history of the study file: my context lacked that commit's date and when the level's rules arrived.
