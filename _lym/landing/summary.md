# gatecli: state when the stays-local line prints, and test it

`lym gate test` prints `gate test: <run label> runs on this machine, not the farm: <reason>`
when a rule keeps a tier run off the farm and the call asked for the farm.
The package doc and some field comments claimed more than the code does about when `beam.gate_host` is read.
The code reads it only on a call with no `--host`, in the hub's own worktree,
with `gate.farm.enabled` true and `gate.farm.listen` set.
This change brings the text in line with that and adds test rows for the line.
No production behaviour changes.

## What changes

- `internal/gatecli/doc.go`: a call whose `--host` names the farm prints one line for each tier run a rule keeps
  on this machine, naming the rule.
  So does a call with no `--host`, in the hub's own worktree with the farm on, whose `beam.gate_host` names the farm.
- The comments on `asksForFarm` (`farmroute.go`), the `placeOn` field (`run.go`)
  and the `testRequest.host` field (`cli.go`) state the same condition on reading `beam.gate_host`.
- `TestRunFarmFallsBackAndRerunsLocally` gains two rows:
  - `a --host farm call with the farm disabled says why`: with `gate.farm.enabled` false,
    stderr names that key as the reason.
    This reaches the line through `--host`, with no `beam.gate_host` value.
  - `a tier kept off the farm under an auto host stays silent`: a tier whose `farm` key is false runs locally
    and prints no `not the farm` line.

## Design decisions

- The text is narrowed to the code; the code is not widened to print the line in more cases.
- The doc promises the line only for runs a rule keeps local.
  In a plain worktree the rules include no case for the worktree being plain,
  so a `--host farm` run there that ends up local need not have a rule to name.

## To check by hand

- The stays-local sentence in `internal/gatecli/doc.go`, in the paragraphs on `beam.gate_host`,
  was found to over-claim for a plain worktree:
  it promised a rule line for each local tier run of a `--host farm` call.
  The sentence now covers only runs a rule keeps on this machine.
  Check that wording against `farmBar` and `runGreenAware`.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
