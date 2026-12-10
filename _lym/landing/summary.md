# Render heddle into one Bolt file per target, HEDDLE.md an index

`HEDDLE.md` in the Bolt checkout used to render every heddle entry of every target in one file.
That covered the agent-file rules, the session prompt entries, the orch prompt entries, the board-policy rules and the Claude settings,
so someone looking for one kind had to pick it out of the others.
Heddle now renders one file for each thing a reader looks for, all at the Bolt checkout's root.
`HEDDLE.md` becomes a short index of those files.

## The files

| File | Shows |
|---|---|
| `HEDDLE.md` | The index: a section per file below, listing every entry that feeds it in render order, with its order, source, slug, where it lands and a one-line summary. |
| `AGENT-FILES.md` | What a worktree's `CLAUDE.local.md` and `AGENTS.override.md` receive, by place and source group, as the old overview showed them. |
| `SESSION-PROMPTS.md` | What is appended to the prompt of every Claude and Codex session (`claude-prompt`, `codex-prompt` and the shared `agents-prompt`). |
| `ORCH.md` | Unchanged: the `orch-prompt` entries, the orch role and its side files. |
| `BOARD-POLICY.md` | The `board-policy` skill's `SKILL.md` as a worktree receives it, fenced: frontmatter, lym's policy, then the hub's rules. |
| `CLAUDE-SETTINGS.md` | The JSON object heddle merges into `.claude/settings.local.json`, each key marked with the entries that set it. |

Each file opens with what it shows and a pointer back to `HEDDLE.md`.
An override warning shows in every file.
The note that the effort defaults were left out shows in `CLAUDE-SETTINGS.md` and the index only.
A file whose targets no entry reaches is still written and says so, so the set of files stays fixed.

## How it is wired

- `heddleengine.BoltFiles` lists every file with its render function, the index first.
  The heddle write path (`lym heddle set` and `remove`), heddle's Bolt replayer and the hub config reconcile each loop over that list.
  They used to name `HEDDLE.md` and `ORCH.md` one by one.
  The replayer claims every listed file, and the reconcile snapshots and restores every listed file on a failed walk.
- `internal/heddleengine/targetviews.go` holds the table of files beside the index (`targetViews`).
  Each row names its file, its title, a one-line description and the targets it shows.
  `overview.go` keeps the index and the place rendering the view files share.
  `overviewPlaces` and `reachedTableRows` now take the targets a file shows.
- `target.go` names `claude-prompt` and `codex-prompt` as constants, so the session prompts file can list them.

## Design decisions

- **A fifth file, `SESSION-PROMPTS.md`.**
  The request listed four files besides the index, and entries aimed at `claude-prompt`, `codex-prompt` or `agents-prompt` fit none of them.
  Those entries reach every session, not only the worktree files or the orch, so they get a file of their own.
  `ORCH.md`'s intro now points to that file, instead of `HEDDLE.md`, for the rest of the orch's prompt.
- **Every non-shared target is shown by exactly one file.**
  `TestRenderBoltFiles` pins this against the target table, so a new target row fails the test until a file shows it.
- **An entry that reaches targets of several files shows in each of them.**
  For example, an entry aimed at `claude-file` and `claude-prompt` has a row in both the `AGENT-FILES.md` and `SESSION-PROMPTS.md` sections of the index.
  Within one file it still shows once, in the section naming every target it reaches there.
- **`BOARD-POLICY.md` shows the rendered skill file**, built by the same function that writes it into a worktree.
  Conditions cannot be checked against a Bolt checkout, so it shows what a repository that meets every entry's condition receives.
  The index marks each entry that carries a condition.
- **File names** are upper case, like `HEDDLE.md` and `ORCH.md`, so they stay apart from the board's lower-case `design-`, `decision-` and `project-` files at the same root.

## Tests

- `TestRenderBoltFiles` (heddleengine, tier0) replaces `TestRenderOverview`.
  Over one store it pins the index sections in order, a row per entry and file, and each file's sections:
  agent-file places with lym's entries folded, both session prompt places, the board-policy skill fenced with the hub's rule after lym's heading, and the settings object with its setters.
  It also checks the one-file-per-target rule, that `ORCH.md` is not written without a role reader, and that a second render changes nothing.
- `TestRenderOverviewSaysWhenTheEffortDefaultsAreLeftOut` now checks the note in the index and in `CLAUDE-SETTINGS.md`, and that `AGENT-FILES.md` does not carry it.
- `TestRenderOverviewNamesAnOverriddenShippedEntry` checks the index row and the `AGENT-FILES.md` section of an overridden shipped entry.
- `TestReplayer`'s `NameAndClaims` requires every file to be claimed at the root and not under a subdirectory.
  Its seed renders every file, so a replay that changes nothing is still empty.
- `TestHeddleCLI` checks that a set renders the entry text into `AGENT-FILES.md` and `SESSION-PROMPTS.md`.
  It now expects the Bolt status after a `claude-file` set to show `AGENT-FILES.md` and `HEDDLE.md` modified.
- The hub reconcile walk test now requires every listed file to be up to date after the walks.
  The Bolt replay integration test now commits every file on origin.

## Merge danger

**Door:** one-way
**Blast radius:** heddle

The new files are committed to the Bolt checkout and pushed by the Bolt sync, so they reach every machine of the hub.
Reverting this change does not delete them from Bolt.
An older lym on another machine does not claim them in its replayer, so it replays a commit of them as a plain cherry-pick.
Its own heddle writes leave them stale until a machine running this build renders them again.
