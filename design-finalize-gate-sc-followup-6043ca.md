# Skip a narrowed .NET tier whose filter selects none of the closure's classes

`finalize-gate-sc-followup-6043ca` · Task · enhancement, gate, dotnet, landing · running · Code-Burler-Review

A diff_only or low-risk narrowing under the dotnet scoper ANDs the selected class terms with the tier's own test filter. When none of the selected classes passes that filter, the tier still builds and starts the test host, then discovers no test. Skipping such a tier means evaluating each tier's vstest filter (categories, traits, names) against the selected test classes before the run, and no code does that today. The ruling on finding F6 of task finalize-gate-scales-with-change accepted the cost of that build rather than add this machinery inside that task.

The arbiter of run finalize-gate-scales-with-change left this work outside the run when it ruled finding F6 of round 1 at Code-Bouncer: Accept the gap as the summary's fifth Design decisions bullet states it. A narrowed .NET tier whose filter excludes every selected class still builds. Its filtered vstest run discovers no test and passes (internal/gatecli/countersdoc.go:62-65), so the landing pays one build and never fails for this reason.
