# Sample Session Output

> **Format version: historical public sample (original runtime version unspecified).** This earlier sanitized example is useful for seeing the coaching style. For the v4.6 decision flow, see the [current walkthrough](docs/SESSION_WALKTHROUGH.md).

The original session excerpt follows.

## Session Header

**Session Integrity:** COMPLETED_VALID
**Evaluation Status:** Evaluate
**Discipline:** Circuit — Stock
**Coaching Persona:** Schumacher + Sabine
**Technical Score:** 304
**Profile Score:** 97
**Combined Score:** 401
**Current Rank:** 9
**Total Points:** 12,032

---

## Coaching Output

The gas pedal repair is a win. Self-report matched the trace: significantly better throttle ownership, especially after the discovery phase early in the run. The session was not clean enough to call a breakthrough, but it was progression-valid. The car stabilized and the late laps got meaningfully faster.

**Session summary:** 15:19 active, 25.16 miles, 98.5 mph average, 161.1 mph max. Input distribution: 73.0% throttle, 12.9% brake, 14.3% coast. The numbers say committed but still using throttle to solve uncertainty rather than patience.

**Lap progression:**

```
1:35.352 → 1:31.753 → [crash lap] → 1:35.412 → 1:33.104 → 1:30.325 → 1:30.111 → 1:26.217 → 1:25.506
```

That is a serious adaptation curve across a single session.

---

## Primary Weakness Identified

The pattern across the session was attempting to drive through dirty moments rather than abandoning them. The session logged 38 dirty or off-track events, 5 impacts, and 22 over-rev events totaling 16.14 seconds above the rev limit.

The core problem: exit throttle was applied before the car finished settling. When the timing was right, it looked strong. When it missed, it became grass, wall, or limiter contact.

---

## RPM and Gear Analysis

Session RPM averaged 5,213. 95th percentile was 6,486. Max was 6,887. Gear distribution was appropriate for the car: 4th at 40.3%, 5th at 33.3%, 6th at 12.5%, 3rd at 11.1%. Gear selection overall was not the problem. The issue was delayed upshift discipline during recovery moments or excitement states.

---

## Danger Zone Analysis

Primary problem zones were 0 to 10% and 40 to 45% track position. The early cascade in lap 2 produced impacts at approximately 3.3%, 4.8%, and 6.6% track position. A second crash sequence occurred around 43% in the final partial lap, with speed dropping from approximately 92 mph to 49 mph.

Coaching note: once a lap is compromised, stop arguing with it. Bank the car, not the ego.

---

## Chassis Behavior

Steering 95th percentile: 13.0 degrees. Yaw 95th percentile: 29.2 degrees per second. Yaw 99th percentile: 43.5 degrees per second. Lateral g 95th percentile: 1.37g. Braking g 95th percentile: 0.95g. Acceleration g 95th percentile: 0.50g.

The car was moving around, but control was not lost. The largest spikes came from consequence events, not general instability. That is an important distinction.

---

## Tire Data

Average hot pressures: FL 32.3 psi, FR 30.9 psi, RL 32.5 psi, RR 31.6 psi. Core temperature averages: FL 184°F, FR 165°F, RL 170°F, RR 159°F. The front left was carrying the load, consistent with the track layout and the car's weight distribution. No setup changes recommended yet. This was still a driver-input correction session.

---

## Equipment Note

Do not move the pedal set forward yet. Run one more session with the current seating position. The self-report indicated more upright posture and better car feel. That is worth protecting before making any hardware adjustments.

---

## Next Assigned Drill

**Duration:** 10 minutes
**Rule:** No rescue throttle. Any time the car goes lazy-wide or puts tires off, lift to neutral, straighten, and abandon the lap.
**Success targets:**
- Under 10 dirty events
- Under 8 over-rev events
- Zero impacts
- At least one lap within 1.5 seconds of best time logged this session

---

## What This Output Demonstrates

This sample shows the full coaching loop the system completes after each session:

- Structured intake data is validated before processing begins
- Telemetry is interpreted as coaching language, not raw numbers
- Failure patterns are identified with specific track position data
- A concrete next drill is assigned with measurable success criteria
- Driver progress state is updated in the ledger for session continuity

The system does not summarize data. It diagnoses patterns, identifies the specific failure mode, and prescribes a targeted correction. That is the difference between a data dump and a coaching output.
