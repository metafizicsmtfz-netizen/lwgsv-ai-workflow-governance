# Case study: Shift Precision

**Decision as of November 30, 2026.** Accepted for offline diagnostics. Production integration was deferred, and grading is unauthorized.

## Question

Can recorded gear, RPM, brake, throttle, and clutch channels support useful coaching about downshifts? A gear signal can show a recorded selection. A throttle pulse in the simulator can have multiple sources. A diagnosis about the driver's technique needs more evidence than either signal supplies alone.

## Test

I started with a synthetic test harness, then replayed three archived sessions spanning a manual H-pattern, electronically controlled sequential, and paddle transmission. Phase 3 compared event timestamps and gear pairs against the prior pass. It retained brief gear selections and gated pedal-coordination analysis by transmission. RPM estimates were fit per gear on one segment, checked on a separate calibration segment, and used for review only on a later segment.

| Recording | Forward selections | Recovered from the prior pass | Brief selections |
| --- | ---: | ---: | ---: |
| Mazda MX-5 ND, manual H-pattern | 62 | 0 | 0 |
| Ferrari F2004, electronic sequential | 265 | 2 | 1 |
| Nissan GT-R GT3, paddles | 223 | 15 | 7 |
| **Total** | **550** | **17** | **8** |

The archived comparison retained all 533 earlier selections. Mechanical engagement had no independent confirmation in any of the three recordings.

## What changed in the diagnosis

Phase 2 had flagged two Mazda downshifts as under-blip candidates. Phase 3 found that the second-gear RPM model's 95th-percentile calibration residual was **5.50%**, larger than the **4.00%** provisional diagnostic band. It suppressed both labels. The conditional simulator measurements remained available.

| Event | Gas peak relative to gear selection | Peak brake deviation from local release trend | RPM label |
| --- | ---: | ---: | --- |
| Mazda downshift A | +84 ms | +11.8 percentage points | Suppressed |
| Mazda downshift B | Same sample | +14.1 percentage points | Suppressed |

The brake deviations describe the trace relative to a locally linear baseline. Intentional release shape, overlapping inputs, and timing jitter remain possible explanations. Paddle and electronic sequential events were ineligible for footwork assessment.

## Reproduce the decisive check

The arithmetic below exercises the wide-uncertainty decision using the rounded published values. It needs only Python 3. The local analyzer also checks transmission eligibility, missing calibration, and whether the estimated error range overlaps a decision boundary.

```python
calibration_p95_pct = 5.50
provisional_band_pct = 4.00

if calibration_p95_pct >= provisional_band_pct:
    print("RPM alignment: suppressed")
```

This check illustrates the decision branch. The original event extraction and empirical calibration require the private session inputs. The [verification notes](VERIFICATION.md) record what was checked for publication.

## Release decision

Use the analyzer offline to review recorded selections and eligible simulator pedal timing. Physical pedal attribution requires synchronized independent pedal channels. Shift completion requires engagement evidence. The provisional RPM model and limited recording set support withholding a diagnosis when uncertain and leave scoring outside the accepted scope.
