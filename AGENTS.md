# Repository Instructions

## Scope and Collaboration

- Follow these rules throughout the repository. Nested AGENTS.md files add rules for their own directories.
- Discuss and agree a proposed work direction and implementation plan before starting a new work package. Continue already authorized work without repeated confirmation.

## Workspace and Boundaries

- Use uv for Python and pnpm for the web application's dependencies and tooling. Platform applications live in `apps/server/` and `apps/web/`.
- Keep the root Python workspace non-package. Put shared development tools in root dependency groups and runtime dependencies in the member that uses them.
- Use the latest stable compatible releases when adding or updating dependencies. Resolve and commit the exact dependency versions in `uv.lock` and the web application's dependencies in a single `pnpm-lock.yaml`.
- Application code must not import research modules. Shared packages must not import application or research modules. Keep reusable model computation independent of platform persistence, HTTP handlers, and application configuration.
- Introduce shared packages when a concrete need establishes their responsibility. Do not create speculative packages or pass dependencies through the root workspace to hide missing member declarations.
- uv's shared resolution and development environment do not enforce import boundaries. Verify clean package installations and dependency ownership when adding cross-package behavior.

## Python and Typing

- Use current Python 3.13 syntax and standard-library capabilities rather than compatibility patterns for older versions.
- Use PEP 695 type parameter syntax for generic classes, functions, and type aliases instead of declaring TypeVar objects solely for those generics.
- Do not add `from __future__ import annotations`. Write annotations that work on the Python 3.13 runtime, using quoted forward references only when required.
- Add precise type hints to function and method parameters, return values, attributes, and meaningful local variables.
- Avoid Any, unparameterized containers, and overly generic types. Use them only when a precise alternative would add disproportionate complexity, and keep their scope narrow.
- Code must satisfy Pyright in strict mode.
- Do not use `# type:` directives merely to silence type-checker warnings. Fix the underlying typing or design issue whenever practical.
- When a root-cause fix is impossible or disproportionately complex, narrowly scope the directive and add a concise one- or two-line explanation of why the suppression is necessary.

## Style and Docstrings

- Ruff is authoritative for linting, import sorting, and formatting. Use single quotes and a maximum line length of 100 characters.
- Separate logical steps within a function or control-flow block with blank lines, including validation, data access, mutation, and result construction. Separate consecutive guards and a guard from the work that follows it when this makes the flow easier to scan. Ruff formatting alone does not establish these boundaries.
- Use `#NOTE` and `#TODO` markers when they clarify a constraint or a concrete follow-up.
- Use Google-style docstrings. Every public method must have a complete docstring with Args, Returns, and Raises sections whenever those sections apply.
- Private methods may use a one-line descriptive docstring. Use a complete Google-style docstring when their behavior, invariants, side effects, or failure modes need explanation.
- Document meaningful exceptions in Raises. Do not list exceptions that cannot escape the method.
- Import standard-library modules first, then third-party packages, then local application packages. Ruff I rules enforce grouping and sorting.
- Use relative imports within the same package and absolute imports across packages. Do not use wildcard imports.

## Design

- Use object-oriented design and SOLID principles where they create clear, testable boundaries. Favor composition over inheritance and keep classes focused on one responsibility.
- Apply dependency inversion through typed Protocol interfaces. Use Protocol for interfaces, not ABC or abstract base classes.
- Avoid marker interfaces, pass-through service classes, and abstractions with only one speculative consumer.
- Keep one-off workflow orchestration in the method that owns it. Extract a private helper only for reused behavior or one cohesive rule or decision. Do not hide unrelated persistence, preference updates, and result construction behind a result-building helper.
- Do not extract a private helper that only forwards one call or constructs one value. Inline the operation at its call site. Public methods may delegate when required by an agreed interface boundary. Review new helpers against these rules before requesting code review.

## Tests and Verification

- Test logic and behavior implemented by this repository. Do not retest third-party functionality, such as Pydantic's built-in schema parsing or validation. Test custom validators, transformations, and integration decisions where they implement repository-specific behavior. Apply this distinction to all libraries and frameworks.
- Mark every test with `@pytest.mark.unit` or `@pytest.mark.integration`. Prefer applying the marker to the test class so all tests in the class inherit it.
- Organize related tests in classes so class-level markers and fixtures can be shared. Use one test class to cover one production class, not a separate class for each method.
- Group function-level or integration behavior by cohesive feature or scenario rather than creating artificial one-test classes.
- Keep tests fully typed and subject to the same lint and format rules as production code.
- Add meaningful behavioral tests with implementation. Do not add placeholder tests to make an empty suite pass.
- Run `uv run --locked --all-packages ruff check .`, `uv run --locked --all-packages ruff format --check .`, and `uv run --locked --all-packages pyright` for Python changes. Run the affected pytest suites when tests exist.
- Add fast checks to pre-commit progressively and use the same commands and locked versions in CI. Do not put model training or complete evaluation runs in commit hooks.

## Generated Files

- Keep datasets, model weights, generated run logs, and temporary outputs outside Git under `data/` or another agreed ignored location. Preserve raw data and its source identity.
- Delete one-off investigation scripts when their work is complete. Retain maintained tooling only for an agreed repeatable workflow.
