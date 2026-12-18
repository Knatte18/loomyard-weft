# Name the operator-step user note in the autonomy notice

The notice built from `operatorStepLine` in `internal/dobbyengine/autonomyfold.go` describes what both autonomy levels do with a step only the operator can take.
It named the hold and the Slack post, but not the user note the run relay now files on such a halt.
The line now says that, at both levels, the run relay files one user note naming the step and the commands that close the note, lift the hold and resume the run.

The change is one string constant; no logic changes.
The wording of the hold and the Slack post is kept, joined to the new clause with a semicolon.

## To check by hand

- Read the new `operatorStepLine` against the user note the run relay files on an `operator-step` halt, and confirm the clause names what that note carries.
  The diff does not touch the relay, so the match was not checked by running it.
- No test was run for this change.
  Check whether a test pins the old notice text and needs the new wording.

## Merge danger

**Door:** two-way
**Blast radius:** dobbyengine
