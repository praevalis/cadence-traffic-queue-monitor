# Web Application Instructions

The root AGENTS.md applies here. This directory owns the platform's web application. Implement its framework and workflows according to the accepted platform design. Python-specific tooling and pytest conventions apply only to Python code.

## Dependencies and Tooling

- Use Node.js and pnpm. Declare web application dependencies and scripts in this directory's package.json.

## Application Boundaries

- Access platform capabilities through the server's agreed API contracts. Do not import server or research implementation code.
- Keep server credentials and privileged operations on the server. Treat configuration delivered to the browser as public.

## Tests and Verification

- Test application behavior implemented by this repository, including user interactions and API integration decisions. Do not retest framework or library behavior.
- Expose the web application's checks through package scripts and use the same commands locally, in commit hooks, and in CI.
