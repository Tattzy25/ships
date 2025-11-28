# Copilot Instructions for this Repository

This repository currently has minimal source content. Based on the workspace, here’s what an AI coding agent needs to know to be productive and avoid false assumptions. Update this file as the codebase grows.

## Repo snapshot
- Repository: `ships` (owner: `Tattzy25`), default branch: `main`
- OS: Windows; default shell: PowerShell (`pwsh.exe`)
- Present directories:
  - `.git/` – initialized git repository
  - `.vscode/` – editor configuration
    - `settings.json` – VS Code workspace settings
    - `mcp.json` – Model Context Protocol configuration (agent integrations)
- No application source files, build scripts, or tests are present yet.

## Development workflows (current)
- Git has been set up; pushing to `origin main` succeeds.
- No build, run, or test commands are defined. Before adding code, prefer creating:
  - A top-level `README.md` documenting project goals and run instructions
  - A language-specific manifest (e.g., `package.json`, `pyproject.toml`, or `Cargo.toml`) depending on your chosen stack

## Conventions and patterns to follow (until code exists)
- Keep Windows + PowerShell compatibility in mind for scripts. Provide PowerShell equivalents of Unix shell commands.
- Place project-wide guidance and automation under:
  - `.github/` – PR templates, issue templates, workflows, and this file
  - `.vscode/` – editor tasks and settings; add tasks to `tasks.json` when introducing build/run/test commands
- Favor explicit scripts over implicit commands. For example, add `scripts` section in the chosen manifest and reference it from documentation.

## Integration points and tooling
- MCP (Model Context Protocol): `mcp.json` exists in `.vscode/`. If you add tools/servers, document their endpoints and auth in `README.md` and reference env vars in a `.env` file.
- CI/CD: No GitHub Actions are present yet. When you add workflows:
  - Place them in `.github/workflows/`
  - Document triggers, required secrets, and cache strategies here with examples

## Expected structure as code is introduced
When you add source, keep a clear boundary between app code, infrastructure, and configuration:
- `src/` – application logic, modules, and entry points
- `tests/` – unit/integration tests and fixtures
- `scripts/` – developer utilities (setup, lint, format, generate)
- `config/` – static configuration files or templates
- `.env` – environment variables; check in a `.env.example` with placeholders

## Examples to include once available
Update this section with concrete, project-specific patterns:
- Typical entry point file path and how to run it
- How modules interact (data flow between components)
- Any custom base classes, decorators, or APIs that define project conventions
- External services used (APIs, databases) and client initialization patterns

## What AI agents should do next
- If no code is present, scaffold the project after confirming the chosen stack (e.g., Node.js/TypeScript, Python, Go). Provide minimal skeleton files and tasks.
- When adding scripts or workflows, prefer PowerShell-friendly commands and document them here with examples.

## Open questions for maintainers
- What stack and runtime should be used (Node/Python/Go/etc.)?
- What is the target architecture and scope (CLI tool, web service, library)?
- Are there required external integrations (APIs, DBs) and standard auth mechanisms?

Once these are clarified, this document should be updated with specific, actionable guidance tied to actual files (examples, commands, and directory references).