The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/full-piecer/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/dobbyengine.TestToldGeometryInvariant_AllowlistOnly:
internal/dobbyengine/seam_enforcement_test.go:58: internal/dobbyengine imports outside its allowlist: piecer.go: github.com/Knatte18/loomyard/internal/agentname

github.com/Knatte18/loomyard/internal/dobbyengine.TestLoadConfig/the_template_defaults:
internal/dobbyengine/config_test.go:154: LoadConfig() = {MaxRuns:3 HubMaxRuns:8 BoardTidyEvery:5 BoardTidyTimeoutMin:30 TaskHeadroom:500 AdoptFixTries:3 GateHoldFactor:1.5 GateHoldMin:90 HaltChaseMin:10 IntakeIntervalMin:60 TriageWaitH:24 OrchWakeBatched:landing,lym-settle ReportBatchMin:60 Piec...

github.com/Knatte18/loomyard/internal/dobbyengine.TestLoadConfig/an_orch_wake_batched_of_run-notice_and_a_report_batch_min_of_5_resolve_as_set:
internal/dobbyengine/config_test.go:154: LoadConfig() = {MaxRuns:3 HubMaxRuns:8 BoardTidyEvery:5 BoardTidyTimeoutMin:30 TaskHeadroom:500 AdoptFixTries:3 GateHoldFactor:1.5 GateHoldMin:90 HaltChaseMin:10 IntakeIntervalMin:60 TriageWaitH:24 OrchWakeBatched:run-notice ReportBatchMin:5 Piecer:haiku ...

github.com/Knatte18/loomyard/internal/dobbyengine.TestLoadConfig/an_empty_orch_wake_batched_batches_none:
internal/dobbyengine/config_test.go:154: LoadConfig() = {MaxRuns:3 HubMaxRuns:8 BoardTidyEvery:5 BoardTidyTimeoutMin:30 TaskHeadroom:500 AdoptFixTries:3 GateHoldFactor:1.5 GateHoldMin:90 HaltChaseMin:10 IntakeIntervalMin:60 TriageWaitH:24 OrchWakeBatched: ReportBatchMin:60 Piecer:haiku PiecerTim...

github.com/Knatte18/loomyard/internal/dobbyengine.TestLoadConfig/an_intake_interval_min_of_5_and_a_triage_wait_h_of_1_resolve_as_set:
internal/dobbyengine/config_test.go:154: LoadConfig() = {MaxRuns:3 HubMaxRuns:8 BoardTidyEvery:5 BoardTidyTimeoutMin:30 TaskHeadroom:500 AdoptFixTries:3 GateHoldFactor:1.5 GateHoldMin:90 HaltChaseMin:10 IntakeIntervalMin:5 TriageWaitH:1 OrchWakeBatched:landing,lym-settle ReportBatchMin:60 Piecer...

github.com/Knatte18/loomyard/internal/dobbyengine.TestLoadConfig/a_halt_chase_min_of_25_resolves_as_set:
internal/dobbyengine/config_test.go:154: LoadConfig() = {MaxRuns:3 HubMaxRuns:8 BoardTidyEvery:5 BoardTidyTimeoutMin:30 TaskHeadroom:500 AdoptFixTries:3 GateHoldFactor:1.5 GateHoldMin:90 HaltChaseMin:25 IntakeIntervalMin:60 TriageWaitH:24 OrchWakeBatched:landing,lym-settle ReportBatchMin:60 Piec...

github.com/Knatte18/loomyard/internal/dobbyengine.TestLoadConfig/a_gate_hold_min_of_30_resolves_as_set:
internal/dobbyengine/config_test.go:154: LoadConfig() = {MaxRuns:3 HubMaxRuns:8 BoardTidyEvery:5 BoardTidyTimeoutMin:30 TaskHeadroom:500 AdoptFixTries:3 GateHoldFactor:1.5 GateHoldMin:30 HaltChaseMin:10 IntakeIntervalMin:60 TriageWaitH:24 OrchWakeBatched:landing,lym-settle ReportBatchMin:60 Piec...

github.com/Knatte18/loomyard/internal/dobbyengine.TestLoadConfig/a_gate_hold_factor_of_0_resolves_as_set:
internal/dobbyengine/config_test.go:154: LoadConfig() = {MaxRuns:3 HubMaxRuns:8 BoardTidyEvery:5 BoardTidyTimeoutMin:30 TaskHeadroom:500 AdoptFixTries:3 GateHoldFactor:0 GateHoldMin:90 HaltChaseMin:10 IntakeIntervalMin:60 TriageWaitH:24 OrchWakeBatched:landing,lym-settle ReportBatchMin:60 Piecer...

github.com/Knatte18/loomyard/internal/dobbyengine.TestLoadConfig/a_worktree_layer's_account_as_a_YAML_integer_loads:
internal/dobbyengine/config_test.go:154: LoadConfig() = {MaxRuns:3 HubMaxRuns:8 BoardTidyEvery:5 BoardTidyTimeoutMin:30 TaskHeadroom:500 AdoptFixTries:3 GateHoldFactor:1.5 GateHoldMin:90 HaltChaseMin:10 IntakeIntervalMin:60 TriageWaitH:24 OrchWakeBatched:landing,lym-settle ReportBatchMin:60 Piec...

github.com/Knatte18/loomyard/internal/dobbyengine.TestLoadConfig/a_worktree_layer's_account_of_a_letter_loads:
internal/dobbyengine/config_test.go:154: LoadConfig() = {MaxRuns:3 HubMaxRuns:8 BoardTidyEvery:5 BoardTidyTimeoutMin:30 TaskHeadroom:500 AdoptFixTries:3 GateHoldFactor:1.5 GateHoldMin:90 HaltChaseMin:10 IntakeIntervalMin:60 TriageWaitH:24 OrchWakeBatched:landing,lym-settle ReportBatchMin:60 Piec...

github.com/Knatte18/loomyard/internal/dobbyengine.TestLoadConfig/a_local_layer's_account_as_text_of_a_number_loads:
internal/dobbyengine/config_test.go:154: LoadConfig() = {MaxRuns:3 HubMaxRuns:8 BoardTidyEvery:5 BoardTidyTimeoutMin:30 TaskHeadroom:500 AdoptFixTries:3 GateHoldFactor:1.5 GateHoldMin:90 HaltChaseMin:10 IntakeIntervalMin:60 TriageWaitH:24 OrchWakeBatched:landing,lym-settle ReportBatchMin:60 Piec...

github.com/Knatte18/loomyard/internal/dobbyengine.TestLoadConfig/a_worktree_layer's_account_of_default_loads:
internal/dobbyengine/config_test.go:154: LoadConfig() = {MaxRuns:3 HubMaxRuns:8 BoardTidyEvery:5 BoardTidyTimeoutMin:30 TaskHeadroom:500 AdoptFixTries:3 GateHoldFactor:1.5 GateHoldMin:90 HaltChaseMin:10 IntakeIntervalMin:60 TriageWaitH:24 OrchWakeBatched:landing,lym-settle ReportBatchMin:60 Piec...

github.com/Knatte18/loomyard/internal/dobbyengine.TestLoadConfig/a_worktree_layer's_plan_ahead_of_false_loads:
internal/dobbyengine/config_test.go:154: LoadConfig() = {MaxRuns:3 HubMaxRuns:8 BoardTidyEvery:5 BoardTidyTimeoutMin:30 TaskHeadroom:500 AdoptFixTries:3 GateHoldFactor:1.5 GateHoldMin:90 HaltChaseMin:10 IntakeIntervalMin:60 TriageWaitH:24 OrchWakeBatched:landing,lym-settle ReportBatchMin:60 Piec...

github.com/Knatte18/loomyard/internal/dobbyengine.TestLoadConfig/a_local_layer's_account_of_auto_loads:
internal/dobbyengine/config_test.go:154: LoadConfig() = {MaxRuns:3 HubMaxRuns:8 BoardTidyEvery:5 BoardTidyTimeoutMin:30 TaskHeadroom:500 AdoptFixTries:3 GateHoldFactor:1.5 GateHoldMin:90 HaltChaseMin:10 IntakeIntervalMin:60 TriageWaitH:24 OrchWakeBatched:landing,lym-settle ReportBatchMin:60 Piec...

github.com/Knatte18/loomyard/internal/dobbyengine.TestLoadConfig/a_local_layer's_gate_host_of_farm_loads:
internal/dobbyengine/config_test.go:154: LoadConfig() = {MaxRuns:3 HubMaxRuns:8 BoardTidyEvery:5 BoardTidyTimeoutMin:30 TaskHeadroom:500 AdoptFixTries:3 GateHoldFactor:1.5 GateHoldMin:90 HaltChaseMin:10 IntakeIntervalMin:60 TriageWaitH:24 OrchWakeBatched:landing,lym-settle ReportBatchMin:60 Piec...

github.com/Knatte18/loomyard/internal/dobbyengine.TestLoadConfig/a_local_layer's_run_watch_of_off_loads:
internal/dobbyengine/config_test.go:154: LoadConfig() = {MaxRuns:3 HubMaxRuns:8 BoardTidyEvery:5 BoardTidyTimeoutMin:30 TaskHeadroom:500 AdoptFixTries:3 GateHoldFactor:1.5 GateHoldMin:90 HaltChaseMin:10 IntakeIntervalMin:60 TriageWaitH:24 OrchWakeBatched:landing,lym-settle ReportBatchMin:60 Piec...

github.com/Knatte18/loomyard/internal/dobbyengine.TestLoadConfig/a_worktree_layer's_run_watch_of_rows_loads:
internal/dobbyengine/config_test.go:154: LoadConfig() = {MaxRuns:3 HubMaxRuns:8 BoardTidyEvery:5 BoardTidyTimeoutMin:30 TaskHeadroom:500 AdoptFixTries:3 GateHoldFactor:1.5 GateHoldMin:90 HaltChaseMin:10 IntakeIntervalMin:60 TriageWaitH:24 OrchWakeBatched:landing,lym-settle ReportBatchMin:60 Piec...

github.com/Knatte18/loomyard/internal/dobbyengine.TestLoadConfig/a_worktree_layer's_retired_test_map_upkeep_loads_and_changes_nothing:
internal/dobbyengine/config_test.go:154: LoadConfig() = {MaxRuns:3 HubMaxRuns:8 BoardTidyEvery:5 BoardTidyTimeoutMin:30 TaskHeadroom:500 AdoptFixTries:3 GateHoldFactor:1.5 GateHoldMin:90 HaltChaseMin:10 IntakeIntervalMin:60 TriageWaitH:24 OrchWakeBatched:landing,lym-settle ReportBatchMin:60 Piec...

github.com/Knatte18/loomyard/internal/dobbyengine.TestLoadConfig/a_retired_test_map_every_other_than_0_and_a_retired_test_map_batch_load_and_change_nothing:
internal/dobbyengine/config_test.go:154: LoadConfig() = {MaxRuns:3 HubMaxRuns:8 BoardTidyEvery:5 BoardTidyTimeoutMin:30 TaskHeadroom:500 AdoptFixTries:3 GateHoldFactor:1.5 GateHoldMin:90 HaltChaseMin:10 IntakeIntervalMin:60 TriageWaitH:24 OrchWakeBatched:landing,lym-settle ReportBatchMin:60 Piec...

github.com/Knatte18/loomyard/internal/dobbyengine.TestLoadConfig/a_local_layer's_retired_test_map_every_of_0_loads_and_changes_nothing:
internal/dobbyengine/config_test.go:154: LoadConfig() = {MaxRuns:3 HubMaxRuns:8 BoardTidyEvery:5 BoardTidyTimeoutMin:30 TaskHeadroom:500 AdoptFixTries:3 GateHoldFactor:1.5 GateHoldMin:90 HaltChaseMin:10 IntakeIntervalMin:60 TriageWaitH:24 OrchWakeBatched:landing,lym-settle ReportBatchMin:60 Piec...

More failures are in the full log.

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
