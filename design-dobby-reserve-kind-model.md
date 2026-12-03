# Dobby reservations carry the first row kind and model

`dobby-reserve-kind-model` · Task · bug, dobby, claude

Depends on: [`account-pick-admission`](design-account-pick-admission.md), [`usage-limit-recording`](design-usage-limit-recording.md)

## Seen (2026-12-03)

`account-pick-admission` review finding F3 (MEDIUM, deferred): dobby records an account reservation with an empty kind and model.
Decision D10 asks for the run's first row's kind and model, but no code reads them before the run starts.
The run's scope had closed, so neither a first-row reader nor an amendment of D10 could be recorded there.

## Idea

Add a reader that resolves a recipe's first row's kind and model before launch, and have dobby's reservation carry them;
or amend D10 so a reservation without them is the design.
