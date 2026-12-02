The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/beamcli/dobbyintake.go:100: wrapped break: // bugNotes reads every open note labelled bug on the board at boardDir,
internal/boardengine/beammodes.go:352: wrapped break: // intakeText is the intake row's value: the minutes between two issue listings, the hours a bug note waits for triage,
internal/boardengine/doc.go:189: wrapped break: // The intake row shows beam.intake_interval_min and beam.triage_wait_h as the prime resolves them,
internal/dobbyengine/intake.go:2: wrapped break: // the listing that starts the intake agent once per beam.intake_interval_min under full autonomy,
internal/dobbyengine/intake.go:62: wrapped break: // Under full autonomy it lists the open issues once per beam.intake_interval_min while the tick schedules,
internal/dobbyengine/intake.go:106: wrapped break: // concludeIntake concludes the intake agent the record names once its report ends with the completion line,
internal/dobbyengine/intake.go:108: wrapped break: // It posts the `[dobby intake]` line, stamped with the prime's level, and records the failed issues,
internal/dobbyengine/intake.go:179: wrapped break: // listIntake lists the open issues when beam.intake_interval_min has passed since the last listing
internal/dobbyengine/intake_test.go:177: wrapped break: // TestIntakeStep_UnderFull pins the prime's dobby under full autonomy over a listing of one trusted issue
internal/dobbyengine/intake_test.go:246: wrapped break: // A bug note filed while the prime sat at true is held once the prime is back at full,
internal/dobbyengine/intake_test.go:342: wrapped break: // a slug of an entry created since the agent started is a note filed, an older one an entry folded into,
internal/dobbyengine/triage.go:21: wrapped break: // The loop waits the probe interval while a run is in flight,
internal/dobbyengine/triage.go:101: wrapped break: // It drops the notes the board no longer holds from the seen, held and due sets,
internal/dobbyengine/triage.go:150: wrapped break: // postTriage posts the `[dobby triage]` line when one is owed and a listed bug note is unseen,
