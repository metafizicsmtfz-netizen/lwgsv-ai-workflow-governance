# Case study: PedalForce

**Decision as of November 30, 2026.** Closed with no additional signal identified for the tested setup and reviewed interfaces. No production integration.

## Question

Can a Fanatec CSL Elite Pedals V2 set connected directly by USB report a brake measurement that continues changing after the game shows 100%? The aim was to distinguish additional load during brake calibration. The rig stayed at a brake force setting (BRF) of 17.

## Test

I built an offline prototype with synthetic inputs to check whether the analysis could distinguish an independent signal from a duplicate of the normalized brake axis. I then reviewed paired USB and Assetto Corsa captures from the rig and traced the strongest alternative lead, the brake-pressure percentage displayed by the installed Fanatec software.

## Evidence

| Source | Observation |
| --- | --- |
| Complete paired capture | The USB brake axis reached 65,535 before the first observed 100% game sample. The game stayed at 100% for 2.757 seconds. The driver reported varying pressure during the interval. The capture showed no new pedal report within that interval. |
| Installed software | Static inspection showed the USB V2 brake-pressure calculation was `Y ÷ 65,535 × 100`. The software copied the resulting value into its pressure event. |
| Reviewed public interfaces | The feasibility record identified calibration and normalized input controls. It found no documented independent live measurement upstream of BRF and clipping for this USB route. |

When the input to the pressure calculation reaches 65,535, the result stays at 100%. Reading the same derived value through another transport would supply the same limit. The software review traced the identifiable publication path from static code. On-wire messages and private interfaces were unverified.

## Release decision

The investigation closed at one complete paired saturation interval. Applied force and the exact timing of the driver's pressure changes were unmeasured. The evidence supports the scoped negative result without a claim about every firmware version, vendor interface, or connection route.

I kept the prototype, paired captures, and decision record in the working archive. A vendor specification for a supported V2 channel that measures before BRF and clipping would be grounds to reconsider. The [verification notes](VERIFICATION.md) describe the provenance of the published observations.
