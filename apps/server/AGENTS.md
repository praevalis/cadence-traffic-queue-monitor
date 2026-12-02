# Server Instructions

The root AGENTS.md applies here. This directory owns Python server code. Implement its framework, persistence architecture, and workflows according to the accepted platform design.

## Schemas and Errors

- Name API and application schemas by entity and operation, using XxxCreate, XxxRead, and XxxUpdate.
- Use the entity name in place of Xxx. Do not introduce competing suffixes such as Response, Input, or Patch when one of the standard names expresses the role.
- Application exceptions must carry both a human-readable message and a stable machine-readable code.
- Exception codes are part of the programmatic contract. Keep them deterministic and do not derive them from message text.

## Database Migrations

- Name Alembic migration revisions with a monotonically increasing four-digit prefix and a concise description, such as `0001_initial`.
- Keep each migration focused on one coherent schema change.
- Alembic migration files must pass the same Ruff lint and format rules as application code.
- Follow the accepted repository rules for ownership, scoped roles, grants, default privileges, and row-level security. Establish those rules through the platform design instead of inventing them during a migration.
- Include a valid downgrade unless the accepted task explicitly documents why reversal is unsafe or impossible.

## Package Boundaries

- Do not import research modules from server code. Consume shared packages and versioned artifacts through agreed interfaces.
- Declare server runtime dependencies in the server's own pyproject.toml. A server Python project must be a uv workspace member.
