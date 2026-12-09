# Place each orch and board rule once, and cut the board policy

Every rule now stands once, in the place `internal/heddleengine/placement-rules.md` gives it.

## What changes

- **Orch role.** The orch rules that hold for every hub, which sat in this repository's heddle entries, move into the role text under `contracts/orchrole`:
  - `orch-role.md`: project membership read from `lym board get`; the fast lane; `land_notice` set in `run_settings` for a "when X lands, do Y"; runs taken over by `lym adopt` kept paused until the operator says go; bench worktrees made with `lym fabric add`; no hand edits of files lym manages; `lym loom decision add`, `circling` and `resume` run in the background.
  - `role-run-calls.md`: how to accept at a review's hard cap under full autonomy, by dropping the task to halts around the accept.
  - The run loop's "tapestry-sized note" now points to the board policy's motif rule.
  - Rules a shipped text already gave are not repeated: the orch note, hub-to-hub mail through creel, release only on a go-ahead, intake only when asked, and running no tests yourself.
- **`lym orch rules`.** The entry it writes is now `repo-orch-rules` (`orchRulesSlug` in `internal/orchcli/rules.go`), for the rules that hold for this repository alone.
  A hub that still holds an `orch-rules` entry keeps it rendering.
  The next `lym orch rules --from` removes it, and the new entry takes its render order, so the rules never render twice.
  `role-findings.md` and the package doc name the new slug.
- **Board policy** (`internal/heddleengine/board-policy.md`) is cut to each rule once:
  - The orch's exceptions under halts and full autonomy are gone, since the autonomy stencils give them.
    The broken "per its autonomy file" reference is gone with them.
  - The mechanics the `ly:board` skill holds are gone: labels, an empty `recipe`, the release payload, what a promote keeps, and how a Sketch runs.
  - The motif threshold replaces "tapestry-sized work":
    a motif only when the work is expected to split into three or more tasks, or its design needs a Discussion with the operator;
    otherwise darn, with `solid` when it needs more review.
  - A Profiles section names every profile `lym board profiles` lists, `lean` and `driver` included, and when to pick it, with no model or bound.
  - A task body must work without the hub's config.
- **Small overlaps.**
  - The first step of the shipped `lym-plan-edits-before-gate` entry no longer repeats `lym-batching`.
  - Both darn make-change fragments no longer tell the writer to file an after-measurement note.

## Design decisions

- The heddle store entries are outside this diff.
  They live in the hub's `heddle.json` and the operator's per-user `heddle.json`, which `lym heddle set` writes live.
  Changing them before this lands and is installed would drop the shipped rules from the orch until then, so they are applied after landing:
  - `repo-orch-rules` for this repository, with `lym orch rules --from`: `update-plugins.sh`, pushing `main` after `lym gate test --upto 2`, Codex disabled, the Haiku context bound, OSL-1046, the sandbox hubs, and idle notes.
    This write also removes `orch-rules`.
  - `operator-rules` for the operator layer, with `lym heddle set --layer operator`, aimed at `orch-prompt`: the Norwegian words, English file and machine names, "er stuck" as a go-ahead, few broad tests, and naming an entry by handle and slug with what it does.
  - `lym heddle remove` for `orch-operator-rules`, `operator-profile` and `motif-threshold`.
- The rule "a note is planned or deleted, never left idle" and the Haiku context bound stay in the repository entry.
  Neither was named for the shipped text, and the Haiku rule names a model and a bound, which a shipped rule may not.
- The project-membership rule now says to read the `project` field with `lym board get`.
  The old claim that a listing gives no membership is dropped, because `lym board list` now carries `project`.

## Merge danger

**Door:** two-way
**Blast radius:** orch
