# Portfolio positioning notes

## GitHub description

AI-assisted Assetto Corsa coaching workflow with Python validation, catalog-controlled decisions, session state, and telemetry evidence review.

## Résumé project title

LWGSVA · AI Workflow Governance for Driver Development

## Résumé bullet

Built a Python-supported AI coaching workflow with structured intake, catalog-based validation, and longitudinal session state. Used telemetry replay and regression tests to define where the system could make a diagnosis and where it had to withhold one.

## Interview framing

I started with a coach that sometimes broke its own rules. I took recurring failures and turned them into specific checks. A GT3 tag could qualify a car for a session, but a verified traffic tag still excluded it. For telemetry, I had a similar decision: the tool could show a gas pulse without claiming who caused it. Shift Precision kept that useful observation, and PedalForce showed when the evidence justified closing an investigation. Both decisions came from looking at what the input could actually tell me.

See the [walkthrough](SESSION_WALKTHROUGH.md) and the [research cases](../README.md#three-decisions-worth-reading) for examples.
