# Ask the parent about the current stop, never an earlier one

When a run stopped twice at the same row, the second notice to its parent could repeat the first stop's question and options.
The notice named the new halt and report, so the parent was asked to decide something already settled.

A row that halts again after a resume keeps the same stop key: the repeat is folded into the row's last history entry.
The arbiter call looked up earlier attempts by that key alone, and so returned the verdict of an attempt whose question the parent had already answered.

## What changes

- **The arbiter call.** An attempt already handed to the parent settles no later stop.
  The next stop at the same key gets a fresh arbiter, within the run's spawn budget.
  A re-run before the hand-back still returns the attempt's verdict, or waits on its live arbiter.
- **The notices.** A notice that asks a question, or says the run stopped, now carries the stop's own reason beside the report path.
  When a landing fixer escalates a decision, that reason names the fixer's report, so the parent finds the options there.
- **Both recipes.** Loom and batten runs get the same behavior.

## Design decisions

- **The settle records decide.** An attempt counts as handed over when they hold a hand-back for its stop key later than its spawn.
  The tackler already used this rule; the check is now one function, `HandedBackSince` in `internal/sheddriver/settle.go`, in place of a copy per recipe.
- **The stop key is unchanged.** Other records and caps are matched by it, so making it differ per halt would reach much further.
- **A spent budget.** A repeated stop now costs an arbiter spawn where it cost none.
  Once the budget is spent, the stop goes to the parent with its reason and no question from an agent.
- **A stop handed back by a driver that writes no settle records**, such as the LLM driver, is still answered by the earlier attempt.

The arbiter wiring of a loom run is tested against real records in `TestWiring_SeamsReadConfigAndRecordsOverAPairHub`.
The same wiring in batten, `loadedArbiterDeps` in `internal/battencli/drive.go`, has no test of its own.

## Merge danger

**Door:** two-way
**Blast radius:** shedarbiter
