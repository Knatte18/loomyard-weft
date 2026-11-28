```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the three wording fixes (F1, F2, F3).

**1. LOW: `docs/overview.md:1421` (F3), where the twin lists of the same escalate-halt set still leave out jacquard.**

The overview now says a jacquard run's fixer escalate halts with `EscalateStopPrefix` and goes to the arbiter first. These statements of the same rule still don't name jacquard:
- `contracts/orchrole/role-landing-halts.md:33`: "on a tapestry, darn or sampler run halts with the landing-escalate prefix". This is the orch's own standing instruction.
- `contracts/specs/landing-fixer-report-spec.md:31`: "to the arbiter first on a tapestry, darn or sampler run".
- `contracts/specs/loom-status-spec.md:134`, `:137` and `:145`: "For tapestry and darn the check is …" and "A tapestry, darn or sampler fixer's escalate halt".
- Go comments with the same list: `internal/landingshed/parentalign.go:127`, `handback.go:3` and `:22`, `doc.go:78`, `fixerrun.go:383`, `internal/battencli/wire.go:1344` and `:1848`, and `internal/battenshed/deps.go:283` and `innerrun_binaryrestep.go:56`.

The code applies the rule to every loom recipe (`internal/loomcli/arm.go`: `if recipeIsLoom(c.recipe) { spec.RestepHold = landingshed.EscalateHalt }`), and `jacquard-recipe.yaml:98` declares `contract: loom`.

These sites were already stale before the fix and lie outside the files the review names.

**2. LOW: `contracts/orchrole/orch-role.md:46` (F2), where a sibling list of task-run recipes still leaves out jacquard.**

`contracts/orchrole/role-beams.md:77` reads "a task run's is a tapestry, motif, darn or sampler row, a beam's is Beam-Up or a later pawl row". The changed line says a task's inner run may be jacquard. I saw this line only as a grep hit and did not read its surrounding paragraph.

The F1 text agrees with its neighbours (`board-policy/SKILL.md` lines 46 and 52–54) and with `raddle-proposal-spec.md:44`.

Outside my lens, and not introduced by the fix: `docs/overview.md:1421` says pawl's escalate goes to the arbiter first, while `landing-fixer-report-spec.md:32` says it goes to the orch on a pawl run.

Tool calls:
1. Read `handback.go`, the `arm.go` routing, and the landing-fixer-report, loom-status and role-landing-halts passages. My context held them only as one-line grep hits or not at all.
2. Read part of `orch-role.md` and `board/SKILL.md`, and grepped `contracts/orchrole` and `plugins` for sibling recipe lists. My context lacked those spans.
