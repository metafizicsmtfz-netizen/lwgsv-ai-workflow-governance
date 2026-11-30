# LoosiesWorld Graduate School of Vehicle Abuse

**An AI-assisted driver development and workflow governance system for Assetto Corsa.**

I built LWGSVA to solve a practical problem. An AI coach could give plausible advice while inventing a session setting, forgetting a previous decision, or reading more into the telemetry than the data supported. I put those decisions behind structured intake, catalog checks, explicit session state, and rules for what counts as evidence.

Start with the [session walkthrough](docs/SESSION_WALKTHROUGH.md) to see how an invalid candidate is rejected, a telemetry channel is excluded, and a mastery decision is made. The [architecture map](PROJECT_STRUCTURE.md) shows where each decision happens.

## What is available

| Area | Status |
| --- | --- |
| Public portfolio | Architecture, case studies, and illustrative intake, rules, and coaching samples. The working catalogs, personal session data, and runtime are maintained separately. |
| Session governance | The working project has discipline-aware catalog checks, environment validation, and session assembly. Its operating rules define preflight, evaluation integrity, telemetry trust, ledger updates, and Professor Lock, which keeps the proof requirement fixed across practice attempts. |
| Shift Precision | Accepted for offline review of recorded gear selections and eligible simulator pedal measurements. Integration was deferred, and grading is unauthorized. |
| PedalForce | Feasibility investigation closed. The tested USB route and reviewed software exposed no independent brake force signal upstream of the configured brake force setting and clipping. |

The [verification notes](docs/VERIFICATION.md) distinguish checks run for this refresh from findings taken from project records.

## How the workflow makes decisions

1. **Before a run**, I capture the driver's intent and self-report. The working assembler checks the car and exact track layout against verified atlas tags and discipline rules, then validates the environment. An empty eligible pool stops the assignment.
2. **After a run**, I review session integrity and telemetry trust. A usable channel can support a measurement. A conflicting channel is recorded as a trust exception and excluded from scoring. Driver self-report can change the coaching or stop the exercise.
3. **Before the next run**, the result follows the session's authority. A scored review updates the ledger. A Professor Lock review checks the frozen metric and threshold, then records mastery or creates the required follow-up attempt.

Python handles parsing, validation, and assembly in the working project. CSV carries catalog and progress data, and JSON defines schemas and stores state. AI interprets the available evidence and turns it into coaching within those limits.

## Three decisions worth reading

- [Output governance](docs/CASE_STUDY_output_governance.md) traces a recurring AI failure to specific validation rules.
- [Shift Precision](docs/CASE_STUDY_shift_precision.md) recovered 17 previously missed gear selections and withheld earlier under-blip labels after checking model uncertainty.
- [PedalForce](docs/CASE_STUDY_pedalforce.md) stopped a feature from moving forward after the strongest candidate signal turned out to be a calculation from the same saturated axis.

## How it started

I noticed an exhaust flame in Assetto Corsa looked wrong, opened the configuration files, and started changing things. Inspecting the system, testing a change, and documenting the result became the way I built the school. When the coaching workflow started repeating mistakes, I could turn those failures into checks the next session would inherit.

The same pattern applies to support triage, QA, and training workflows. If a decision depends on a verified field, an approved option, or evidence from a specific source, the workflow should make that dependency visible before someone acts on the output.
