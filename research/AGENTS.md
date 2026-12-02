# Research Instructions

The root AGENTS.md applies here. These rules govern annotation, data preparation, experiments, training, and offline evaluation.

## Code and Experiment Ownership

- Keep importable research code under `src/research/` and behavioral tests under `tests/`. The distribution is named `cadence-research` and the import package is `research`.
- Run research commands from the repository root with `uv run --locked --package cadence-research`. Declare each runtime dependency in research/pyproject.toml.
- Keep experiment definitions, hypotheses, configurations, and concise conclusions under `experiments/`. Reuse implementation code rather than copying a pipeline for every variant.
- Use `notebooks/` for exploration. Reported results need reproducible command-line entry points that do not depend on notebook execution order.
- Keep manuscript sources and figure definitions under `paper/`. Generate tables and figures from recorded results.
- Introduce shared packages only after a concrete reuse need establishes their interfaces. Research must not depend on application handlers, database models, or server configuration.

## Data and Labels

- Follow the stable dataset selection and preparation requirements. Preserve original videos, source identifiers, and content hashes.
- Store prepared data, checkpoints, and generated run outputs under ignored `data/`. Do not place generated artifacts beside source code or commit large files.
- Version annotation definitions, label revisions, split manifests, preprocessing settings, and approach configurations. Preserve the mapping to source frames and actual presentation times.
- Treat timestamp gaps, partial visibility, occlusion, and queues beyond the visible region explicitly. Do not invent exact ground truth for observations a reviewer cannot establish.
- Keep duplicate files, paired camera modalities, and related temporal observations together when assigning data roles. Prevent overlap or adjacent-frame leakage across splits.
- Keep development, monitoring calibration, and final evaluation distinct. Do not use final evaluation footage for repeated method selection or tuning.
- Record the sampling method and condition coverage for labeled reviews. Incident-selected samples alone cannot establish overall accuracy.

## Experiments and Publication

- Record the hypothesis, baseline, comparison protocol, and expected evidence before a substantive experiment. Preserve an unchanged baseline and retain negative results.
- Record the code revision and working-tree state, resolved configuration, data and annotation versions, model initialization, random seeds, and hardware for every reported run.
- Compare methods on the same data and operating conditions. Include relevant ablations and repeated runs, and account for temporal correlation when reporting uncertainty.
- Distinguish natural footage from synthetic faults and degradation. Synthetic experiments do not establish performance under every real condition.
- Report quality and latency together when comparing deployable candidates. Identify the hardware, processed frame rate, and sampling policy behind performance claims.
- Never fabricate measurements, citations, annotations, or conclusions. Distinguish measured results from hypotheses and estimates.
- Verify data and publication rights before sharing footage, annotations, or derivative artifacts. Preserve attribution and applicable terms.
- Do not allow drift warnings or an experiment result to promote a model automatically. Deployment requires an explicit decision with compatible preprocessing and configuration.

## Review and Cleanup

- Keep small experiment summaries and reproduction commands understandable without a developer's local output directory. Identify large artifacts and explain how they can be obtained.
- Remove one-off scripts after their investigation ends. Keep repeatable research commands in the package with clear ownership and meaningful tests.
- Test preprocessing and inference consistency when behavior is shared with serving code. Include data-boundary and timing cases that affect queue labels or evaluation.
