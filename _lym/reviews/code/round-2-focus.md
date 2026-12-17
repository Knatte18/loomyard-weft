---
round: 2
focus:
  - "docs/research/area-trial-sandboxes-round-3.md, the cs section, its step table row and its findings list, and _lym/landing/summary.md: do the accounts of what happened after the cs writer's commit (the verify gate's tented dotnet build, the gate fixer, the hibernation and the awake time) agree with the gate run records under /home/knatte/Code/lym-csharp-LYMHUB/_bolt/.lym/gate/runs and with journalctl -k?"
  - "The same report and landing summary: does every duration, clock time, zone and actor given for the missing host git policy on cs and sbone (holds, policy copies, approval, hold lifts) agree with each hub's _bolt/_lym/events/hub-events.jsonl and the loomyard creel mails? The report states its times are UTC unless marked."
  - "The report's lyt section: does its account of the landing deploy (when landing.deploy was set and cleared, when the Land row ran, whether a deploy ran) agree with lyt's hub-events.jsonl and traces and with Landing in internal/battencli/land.go?"
  - "The report's cs drift capture account: are the number of rounds, who resumed the run, the cause of the start timeouts and how the failed capture was passed each stated as the run's status.json, hub-events.jsonl and cs creel mails record them?"
  - "The report's claims about what was not shown or could not be attributed: check each against the archived traces of sb-greet-shout, the task traces of cs-quantity-iszero and lyt's gate run records under _bolt/.lym/gate/runs for tented starts and tier runs."
  - "The report's account of sbone after the holds were lifted: does the stated reason the writer stayed uncommitted, and the gate run stayed undone, agree with sbone's creel journals and run status.json?"
  - "Do Setup, the step table, the per-hub sections, the not-run list, the index entry in docs/research/README.md and _lym/landing/summary.md give the same result for every step on every hub, and name the lym build or builds the runs used?"
  - "Does every finding the report lists have a board note that the report names, do the note bodies agree with the report, and does the finding count in _lym/landing/summary.md match the report's list?"
  - "shuttle.tenting on cs and sbone: does what the report says about the switch's state and the reason for it agree with the board entry's rule and with what is recorded in the run's records and parent mails?"
---

Round 1 found the report's accounts at odds with the hubs' records in several places. These entries send a fresh reviewer to the records behind each account and to the agreement between the report and the documents that repeat it.
