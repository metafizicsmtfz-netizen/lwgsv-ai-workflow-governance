# Session walkthrough

This synthetic example uses aliases and invented telemetry to explain the operating rules. It represents a v4.6 decision trace, with environment values and catalog identities omitted. No simulator session or ledger entry was created for the example.

## 1. State the intent and freeze the proof

| Intake field | Example value |
| --- | --- |
| Mode | Training |
| Discipline and discipline profile | Circuit GT3, `circuit_gt3` |
| Priority | Clean braking-zone entries over consecutive flying laps |
| Evaluation status | Observe Only |
| Driver technical level | Intermediate |
| Curriculum and arc | Professor Lock, `demo-clean-entries` |
| Faculty Track | Off |
| Selection tier | `PRIMARY` |
| Self-report | “I feel comfortable. I sometimes rush the entry after a fast lap.” |

The arc starts active. Its lesson target is repeatable braking-zone entries. The proof metric is the number of laps with zero off-track flags. The threshold is three out of three, measured over the first three complete flying laps after warm-up. The metric, threshold, and window freeze at run start.

## 2. Reject the excluded candidate before assignment

| Candidate | Verified tags represented in the example | Result |
| --- | --- | --- |
| Car A | `gt3`, `traffic_vehicle` | `EXCLUDED`. The global traffic exclusion takes precedence over the GT3 tag. |
| Car B | `gt3` | `PRIMARY`. The verified GT3 tag qualifies. |
| Layout B | `circuit` | `PRIMARY`. The verified layout tag qualifies. |

Car A is rejected before reservation. The instructor deliberately selects Car B and Layout B from the compatible pool. The car represents the declared discipline. The layout provides repeatable braking references to expose whether the driver rushes an entry on successive laps. The example assumes environment validation succeeded and preflight confirmed the combo and telemetry.

The compatibility decision can be checked independently of the later coaching. During the refresh, the three tag combinations above were checked against the local classifier and returned the displayed results. The related traffic-exclusion regression also passed. See [verification notes](VERIFICATION.md).

## 3. Review only the evidence that supports the decision

| Evidence | Sample result | What it supports |
| --- | --- | --- |
| Lap markers and off-track flags | Warm-up had one flag. Flying laps 1, 2, and 3 each had zero. | Three qualifying laps met the frozen threshold. Warm-up falls outside the proof window. |
| Brake trace | Braking began 13 m later on lap 3 than on lap 2 at the selected corner. | A more variable braking reference at that corner. |
| Tire temperature | Logger and simulator display disagreed for the same period. | Telemetry Trust Exception. Exclude the channel from the review's conclusions. |
| Driver self-report | “I was trying to make up time on the last lap. No discomfort.” | Context for the later braking point and the next coaching cue. |

**Example coaching.** You kept all three flying laps inside the track limits. At the selected corner, your brake application began 13 m later on the third lap, matching your report that you were trying to make up time. For future practice, pick one braking marker and commit to it before turn-in.

## 4. Record the disposition

The completed observation has integrity `COMPLETED_VALID`. The mastery disposition is `MASTERED` because the three laps in the frozen proof window met the threshold. The arc closes, no new attempt is required, and this Observe Only session adds no score or rank points. A repeat, transfer, or supporting-lesson disposition would require a complete validated setup with a new session ID in the same response.
