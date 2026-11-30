# Project Structure Overview

This portfolio documents the LWGSVA working system through public examples and case studies. The diagram describes the working workflow. The files below are the materials available to a reader of this repository.

```mermaid
flowchart TD
    A[Driver intent and self-report] --> B[Read session state and standing when required]
    B --> C[Check verified car and layout tags against discipline policy]
    C -->|Required files missing or no eligible selection| X[Stop assignment]
    C -->|Eligible| D[Assemble and validate environment]
    D -->|Invalid| X
    D -->|Valid| E[Issue session ID and freeze graded setup]
    E --> F[Run preflight and confirm setup]
    F -->|Failed under default handling| O[Observe only if usable evidence exists]
    F -->|Pass| G[Run session and review integrity]
    G --> H[Check telemetry sources and driver self-report]
    O --> H
    H -->|Insufficient basis for a finding| S[Withhold finding and record reason]
    H -->|Usable evidence| J[Coach within the session's authority]
    J -->|Scored result| K[Update progress ledger]
    J -->|Usable Professor Lock attempt| L[Check the frozen proof]
    L -->|Mastered| M[Close mastery arc]
    L -->|Repeat, transfer, or supporting lesson| N[Validate next setup and issue a new session ID]
```

## Public files

| File | What it shows |
| --- | --- |
| [README](README.md) | Purpose, scope, and current status |
| [Session walkthrough](docs/SESSION_WALKTHROUGH.md) | A synthetic trace from intake to mastery disposition |
| [Original output governance case](docs/CASE_STUDY_output_governance.md) | How recurring AI drift became validation requirements |
| [Shift Precision case](docs/CASE_STUDY_shift_precision.md) | Offline replay, transmission eligibility, and suppression of weak diagnoses |
| [PedalForce case](docs/CASE_STUDY_pedalforce.md) | A scoped negative finding and the decision to close |
| [Verification notes](docs/VERIFICATION.md) | Evidence sources, tests, and outstanding discrepancy |
| [Historical session output](sample_session_output.md) | Earlier sanitized coaching output |
| [Intake console](examples/sample_intake_console.html) | Browser example that formats intake as JSON |
| [Validation rules](examples/sample_validation_rules.json) | A compact specification showing how checks are expressed |
| [Portfolio positioning notes](docs/POSITIONING_NOTES.md) | Short descriptions for a résumé, GitHub, or interview |

## Working system boundaries

- **Catalogs and state.** Verified car and layout tags drive eligibility. Selection, progress, and curriculum state carry across sessions. A graded setup freezes selection identity and intent when its ID is issued.
- **Assembly and validation.** Eligibility is checked before pool reservation. Transfer requires exact verified keys and justification. Environment fields come from controlled references and are validated before use.
- **Evidence and coaching.** Review considers integrity, channel trust, and self-report. A Faculty Track shapes the lesson without affecting scores. An unreliable channel can be excluded while sound evidence still supports a narrower finding.
- **Progress and research.** Scoring and mastery have distinct records and rules. Offline investigations have defined dispositions before any integration decision.

For the readable path through these boundaries, see the [session walkthrough](docs/SESSION_WALKTHROUGH.md).
