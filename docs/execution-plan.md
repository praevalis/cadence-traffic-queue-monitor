# Cadence Execution Plan

Track work in concise, independently reviewable slices. Work packages use whole numbers such as WP2. Slices use identifiers such as WP2.1 and normally fit within three or four primary commits. Mark completion only when the deliverables and checks exist.

## WP0: Requirements and Data Foundation

- [x] WP0.1 Establish product requirements, including model experimentation, stream recovery, and model monitoring and maintenance.
- [x] WP0.2 Evaluate footage and select Bellevue 116th as the primary scene, with AAU RainSnow as fallback footage.
- [x] WP0.3 Establish dataset preparation requirements, including source identity, timing, visibility, preprocessing, and camera configuration.

## WP1: Labeled Data and Offline Baseline

Agree the annotation approach before implementation. Use the selected footage and dataset handling requirements from WP0.

- [ ] WP1.1 Establish annotation rules and tooling, verify pilot windows and approach regions, and produce pilot labels with an independent consistency review.
- [ ] WP1.2 Build reviewed evaluation data with separate development, monitoring calibration, and held-out splits, defined metrics, and acceptance targets justified by development evidence.
- [ ] WP1.3 Implement a reproducible offline detection, tracking, and queue-estimation pipeline with source, model, and configuration provenance.
- [ ] WP1.4 Measure baseline quality, compute cost, and frame-sampling sensitivity, and report failures, hardware, limitations, and reproduction commands.

Complete when reviewed labels, reproducible evaluation, and baseline measurements can inform platform design. Resolve ambiguous and unknown observations. Keep held-out footage out of iterative tuning and distinguish offline measurements from live-performance claims.

## WP2: Platform Design and Workflow Planning

Use the measured offline baseline to guide design. Only the first slice is defined.

- [ ] WP2.1 Produce `architecture.md` and `data-model.md`, then revise the execution plan into complete workflows with dependencies and execution estimates.

The design must define system boundaries, interfaces, processing and recovery lifecycles, data ownership, persistence, and provenance. Agree the design before defining further slices and package numbers.

## Remaining Scope

Assign these requirements to workflow-sized packages through WP2.1. Detailed requirements remain in the PRD.

- Implement camera setup, live capture and replay, bounded processing, runtime instrumentation, and recovery.
- Support approach configuration, live inspection, queue history, traffic alerts, and retained evidence.
- Evaluate forecast baselines and expose availability states to operators.
- Complete reproducible model adaptation with baseline quality and latency comparisons.
- Implement model health monitoring, incidents, and labeled review that distinguishes suspected drift from confirmed regression.
- Support candidate evaluation, explicit promotion, compatible configuration, and rollback.
- Verify held-out quality, monitoring controls, failures, and two-stream behavior, and produce reproducible portfolio evidence.

Instrumentation and provenance must support monitoring from the start of platform implementation. Drift warnings must not trigger automatic retraining or promotion. Claims must match measured evidence.
