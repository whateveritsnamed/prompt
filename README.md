# README

Rules for coding agents on apps and other software projects. `AGENTS.md` is read by Cursor, Claude Code, and Codex.

The rules are mandatory. An agent learns the project from its documentation before changing it, follows those documents, and asks when the work is unclear or not covered. It keeps the code small, focused, and consistent with what is already there.

The agent reads and follows the project's own folders. `rules/` holds the rules and overrides general habits. `docs/` holds the broader description of how the project works. Other documentation folders count the same way. When a feature needs a file, the agent suggests one in `rules/`, `docs/`, or another related place.
