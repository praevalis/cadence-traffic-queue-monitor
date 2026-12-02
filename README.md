# Cadence

Cadence is a traffic queue monitoring project for fixed intersection cameras. It combines research on vehicle detection, tracking, and temporal queue estimation with an operator platform for inspecting estimates and their evidence. The product scope includes forecasts, stream recovery, and model monitoring and maintenance.

## Repository Organization

| Component | Responsibility |
| --- | --- |
| `research/` | Data preparation, experimentation, model training, and offline evaluation. |
| `packages/` | Reusable code shared by research and the platform. |
| `apps/server/` | The platform's Python server. |
| `apps/web/` | The platform's web application. |
| `docs/` | Project documentation, organized in the [documentation index](docs/README.md). |
| `data/` | Datasets, model artifacts, and generated experiment outputs. |

## Python Setup

Install uv, Python 3.13, and Node.js for Pyright, then run these commands from the repository root:

```sh
uv sync --locked --all-packages
uv run --locked --all-packages pre-commit install
```

The root project coordinates the workspace and development tools. Each Python member declares its own runtime dependencies. The committed `uv.lock` records exact dependency versions.

Run Python commands in the research member with:

```sh
uv run --locked --package cadence-research python
```

Use `--package cadence-server` for server commands.

## Web Setup

Use the Node.js version specified in `apps/web/.node-version` and the pnpm version pinned in `apps/web/package.json`. Install the web application's dependencies from its directory:

```sh
cd apps/web
pnpm install --frozen-lockfile
```

The web application owns its manifest and lockfile. It does not use a root pnpm workspace.

## Quality Checks

Run the shared checks from the repository root:

```sh
uv run --locked --all-packages ruff check .
uv run --locked --all-packages ruff format --check .
uv run --locked --all-packages pyright
uv run --locked --all-packages pre-commit run --all-files
```

Python targets version 3.13 exclusively. Ruff controls linting, import sorting, and formatting, with single quotes and a 100-character line limit. Pyright runs in strict mode. The commit hooks run the same Python tools from the locked workspace.

Use pytest for behavioral tests under each member's tests directory. Every test must have a unit or integration marker. Run the Python test suites with:

```sh
uv run --locked --all-packages pytest
```

An empty test suite exits with pytest's no-tests-collected status. Lint and type checks do not establish model quality or application behavior.

## Research Reproducibility

Keep raw data unchanged. Commit experiment definitions and small result summaries, while storing generated outputs under `data/`. Identify the code revision, resolved configuration, data and annotation versions, split assignments, model initialization, random seeds, and hardware for each reported run. Record whether the working tree had uncommitted changes.

Preserve an unchanged baseline, retain negative results, and keep final evaluation footage out of repeated tuning. Generate paper tables and figures from recorded results. Model artifacts must identify compatible preprocessing and configuration. Training and serving dependencies must be declared by their owners, even though uv resolves the workspace together.
