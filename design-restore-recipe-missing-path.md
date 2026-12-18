# Base/head build recipe built on git restore fails whole when a path is missing at the revision

`restore-recipe-missing-path` · Note · bug, stencil

Imported from [issue #504](https://github.com/Knatte18/loomyard/issues/504).

## What happened

An agent at Darn-Write built a base and a head side of a change for comparison with a recipe built on `git restore --source=<rev> -- <paths>`.
The recipe fails as a whole when one listed path is missing at that revision, for example a moved file.
The agent's note:

> The base/head build recipe (`git restore --source=<rev> -- <paths>`) fails as a whole when one path is missing at that revision, as a moved file is.
> My first restart and head builds were therefore base code; I caught it and rebuilt each side with the paths it has.

## Why it is abnormal

The failure left the first builds as base code under a head label, so the comparison was silently wrong until the agent noticed.
The note does not say whether the recipe comes from lym guidance or from the agent; if lym supplies it, it should handle paths absent at a revision, or say how to list the paths each side has.

## What to do

Check whether a lym stencil or skill hands agents this recipe.
When it does, make it skip or report paths missing at the revision, and make a failed restore stop the build instead of leaving the old tree.

copies-follow-graph/Darn-Write.md
