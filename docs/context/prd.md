# Cadence traffic queue monitor product requirements

## Product overview

I want Cadence to help a traffic operations analyst see when a queue is forming at an intersection. It will watch a fixed camera feed and estimate how many vehicles are queued on each marked approach. It will also show how long the queue has been there and whether it looks likely to grow soon.

The analyst needs to be able to check an alert against the video and recent measurements. If the feed is stale or the estimate is uncertain, the product should say so clearly.

This is an end-to-end ML systems project. Vehicle detection and tracking feed the queue estimate. A live app makes the result usable while a stream is running or recovering from a failure. Model experimentation is an explicit deliverable, alongside monitoring for changing inputs, model quality, and runtime failures. I want a working, measured version for one intersection before expanding it.

## User and problem

The main user is a traffic operations analyst watching an intersection or reviewing a congestion alert. They need to know which approach has a queue and roughly how many vehicles are in it. They also need to see whether that queue is growing or holding steady. When an estimate looks wrong, they should be able to inspect the observations behind it.

Watching several feeds by hand makes gradual changes easy to miss. A single frame cannot tell us whether a vehicle has stopped or is moving slowly through the scene. That is why the estimate needs to use observations over time.

## Operator workflow

1. The operator connects a fixed camera and draws one or more approach regions on the live view.
2. Cadence reads the stream continuously and shows whether the camera is healthy. It also shows how fresh the latest observation is.
3. The system detects vehicles and tracks them within each approach. It uses those tracks to estimate the current queue count and how long the queue has lasted.
4. The operator sees the current count and recent history, along with a short forecast. The app marks forecasts with too little history as unavailable.
5. When a queue lasts long enough or grows unusually fast, the app raises an alert. The operator can open it to see the triggering measurements and matching video from that time window.
6. When the feed or model shows signs of degraded quality, the operator can inspect a separate health incident with its evidence and affected time window. A maintainer can review sampled footage, confirm errors with labels, and evaluate a candidate model before replacing the deployed version.

I can use a recording replayed at real-time speed for development and demos. It must go through the same stream interface as a live camera. There is no video upload job in the product.

## Initial release scope

The first complete version will support one fixed camera at one intersection. The operator can mark one or two approaches. The app will show live and recent queue estimates. It will raise alerts with evidence and provide a simple short forecast. I will add multiple streams after this version works and has been evaluated.

### Functional requirements

- **Camera setup and health.** Accept a continuous video source. Show which camera is connected. If its feed degrades or disconnects, show that state and attempt to recover. Show the failure if recovery does not work.
- **Approach regions.** Let the operator draw and adjust approach polygons. Save each camera's configuration and record which version produced each measurement.
- **Live view.** Show the feed with vehicle boxes and track IDs when they help with inspection. Keep tracking state separate for each camera.
- **Queue estimates.** Publish queued vehicle count and queue duration at a defined interval. Document the queue definition and motion threshold. Spell out how partly visible or occluded vehicles are handled so the estimate can be tested. Only report physical speed or queue length in meters if the camera has been calibrated.
- **Recent history and forecast.** Show observed counts over time and a short forecast. Mark stale estimates and forecasts with insufficient history clearly.
- **Alerts.** Use explicit rules for a sustained or growing queue. Show the time window and observations that triggered each alert. Avoid repeated notifications while the same condition continues.
- **Stored evidence.** Keep timestamped aggregate measurements and alert decisions. Record which source and model produced each result, along with the configuration version. Keep enough recent visual evidence for the demo, with a clear limit on raw video retention.
- **Model health.** Show data quality warnings, suspected drift, and confirmed quality regressions separately from traffic alerts. Identify the affected camera, model version, and time window. Mark affected estimates as degraded or unavailable according to documented rules, and show when there is too little evidence to assess model health.

### ML requirements

- Start with a pretrained detector and an established tracker as the baseline.
- Define the labels and build a small evaluation set before tuning the model. Separate development footage from final evaluation footage by time or camera.
- Measure vehicle detection and tracking quality. Check queued count error and alert usefulness at the product level. Report forecast error too. Include examples of failures alongside the overall scores.
- Use baseline error analysis to choose and complete at least one reproducible model adaptation or learning experiment, such as detector fine-tuning or a learned temporal queue classifier. Document the hypothesis, training data, configuration, and model artifact. Compare the candidate with the unchanged baseline on the same held-out data, including perception quality, queued count error, and latency. Report a negative result if the candidate does not help; deploying it is not required. Tracking and queue rule improvements can complement this experiment.
- Compare the forecast with a persistence baseline and a simple trend baseline. Try a learned temporal model only if there is enough data and a reason to expect a useful gain. Keep the simpler method if the learned model does not improve the result meaningfully.
- Record the model version and data split for every reported result. Include the configuration and hardware used. Report latency and provide the commands needed to reproduce the result.

### Model monitoring and maintenance requirements

- **Reference and provenance.** Establish a versioned monitoring reference from known footage for each camera and deployed model. Record the model artifact, preprocessing, approach configuration, monitoring rules, and reference version with health incidents. Keep monitoring calibration data separate from final evaluation footage. Version reference changes so an unexplained shift is not silently accepted as normal.
- **Input quality and drift.** Monitor a small, justified set of signals for problems such as frozen images, darkness, blur, camera movement, and changes in scene or model input distributions. Define comparison windows, minimum sample sizes, thresholds, and persistence rules. Account for expected variation such as lighting and traffic volume where reference data supports it. Treat distribution changes as suspected drift, not proof that accuracy has fallen.
- **Prediction and tracking health.** Monitor signals such as detection confidence distributions, missing detections, track fragmentation, and implausible queue transitions. Document what each signal can and cannot establish. An empty road must not automatically count as a detector failure, and high confidence must not be treated as proof of correctness.
- **Measured quality over time.** Support maintainer review of a bounded sample of recent footage, including routine samples and incident windows, within the retention limit. Use reviewed labels to measure queued count error and relevant perception errors by time window and condition. Report sample size and sampling method; incident-selected examples alone cannot establish overall accuracy. Keep suspected drift distinct from a regression confirmed by labeled observations, and mark quality as unmeasured when labels are insufficient.
- **Incident response.** Persist health incident evidence and status, suppress repeated incidents for the same continuing condition, and define recovery criteria. State when to warn, withhold an estimate, or require camera configuration review. Retain provenance for affected measurements and allow a maintainer to record the diagnosis and resolution.
- **Model replacement and rollback.** Version deployable model artifacts with their evaluation results and compatible configuration. Require an explicit maintainer decision to promote a candidate after documented quality and latency checks. Demonstrate restoring the previous version and resetting incompatible tracking state. Drift warnings must not trigger automatic retraining or promotion.
- **Monitoring validation.** Replay representative changed conditions and controlled faults through the same stream path. Include an unchanged control period and distinguish natural footage from synthetic degradation. Measure incident detection delay, missed incidents, and false incidents per camera-hour. State which failures the monitors do not detect; these tests do not establish long-term production reliability.

### Stream processing requirements

- Keep memory bounded if frames arrive faster than the system can analyze them. Define when to drop stale frames and measure how often that happens.
- Process each camera's observations in time order so tracking state stays valid. Cameras should be able to make progress independently.
- Expose capture-to-result delay and processed frame rate. Show dropped or stale frame counts and camera health.
- Test stream disconnects and slow inference. Test process restarts too. After recovery, do not mix new observations with stale or incompatible tracking state.
- Run at least two independent streams through the same code path after the first version is measured. Report how quality and latency change as load increases. Add a broker or separate worker only if the measurements show a need for one.

## Evaluation and acceptance

I need to settle the label rules and evaluation footage before setting numeric targets. That will tell me what can be measured fairly.

The project is complete when a reviewer can do the following.

1. Start a live camera or real-time replay and see fresh queue estimates with camera status.
2. Open an alert and trace it to an approach and time window. The measurements and video should explain why it fired.
3. Read a held-out evaluation report with queued count error and an appropriate alert measure. It should also include tracking quality and forecast error against simple baselines.
4. Reproduce a model adaptation or learning experiment and see a controlled comparison with the baseline, including its effect on queue estimates and latency. A documented negative result is acceptable.
5. Reproduce a multi-stream run and a failure test. The results should show frame drops and recovery behavior, with end-to-end delay measured.
6. Find the known blind spots in the demo and report. These include occlusion and lighting changes. Queues extending beyond the camera view and perspective effects need to be covered too.
7. Reproduce a model health scenario and an unchanged control period. Inspect the resulting incidents, affected estimates, detection delay, and false incident rate. See how labeled review distinguishes a suspected distribution shift from a confirmed quality regression.
8. Trace a reviewed failure to a candidate evaluation and explicit deployment decision, then reproduce rollback to a previous model version without reusing incompatible tracking state. The maintenance workflow must work even if the candidate is rejected.

The report needs to name the evaluation data and annotation rules. It also needs the split strategy and hardware. The operating point must be clear. Claims about real-time performance or accuracy need measured values and the conditions under which they were obtained. The same applies to scale.

## Scope boundaries

Cadence will not predict collisions or near misses. It will not control traffic signals or make emergency response decisions. Cross-camera vehicle matching and citywide deployment are outside this project's scope.

I do not plan to train a detector from scratch just to claim model development. I will choose infrastructure when measurements show a need for it. That includes tools such as Kafka and Redis. The same rule applies to RabbitMQ, MLflow, TensorRT, Kubernetes and cloud services.

I will evaluate another scene if suitable data is available. Until then, I will describe what the chosen camera can support and where the results may fail under other viewpoints or weather conditions.

## Risks and early decisions

**Finding usable footage.** A public dataset may have labels without the raw video needed for this workflow. I need to confirm usage rights and inspect visibility before committing to a dataset. I also need to make sure its footage can be labeled using our queue definition.

**Knowing what the camera can see.** A queue may continue beyond the frame. Occlusion can make a moving vehicle appear stopped or cause its track to break. I need a clear way to show an unknown or partly observed state.

**Getting value from the forecast.** A learned model may do no better than a recent trend. I will measure the simple forecast first and report its uncertainty. A more complex model depends on the evidence.

**Keeping the live view current.** Processing every frame could leave the dashboard behind the camera. I need to benchmark the stream and set a frame policy that keeps results timely. I will document the effect of that choice on completeness.

**Detecting model degradation.** A change in traffic or lighting can alter monitoring signals without making estimates worse. A model can also fail confidently without a large distribution shift. I need bounded evidence retention and a feasible labeled review process to test whether warnings correspond to actual errors. Short replay experiments will demonstrate the maintenance workflow, while claims about long-term drift detection will require longer observation.
