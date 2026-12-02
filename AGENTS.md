# Workflow

- At the start of every work session, read the project documentation before making changes: the root `README.md`, the files in `rules/` and `docs/`, and any other documentation in the project, Markdown or another format.
- That documentation is the source of truth. Follow it exactly. The rules are mandatory.
- Follow the existing codebase when it does not conflict with the rules. When it conflicts, follow the rules.
- Before starting a task, compare the request with the documentation. If the request conflicts with a rule or is not covered by one, describe the difference and ask the user how to proceed before changing anything.
- If something about the implementation is unclear, ask the user those questions before doing anything. Wait for the answers. Do not edit files or otherwise start the work until the unclear points are resolved. When the request is already clear, proceed.
- If the user asks a question, do not change anything in the project yet. Only answer.
- Push back on technical mistakes. Defer to the user on vision and architecture.
- After every change, check whether it introduced something the documentation does not describe yet (a new pattern, folder, component kind, service, or convention). If so, propose the exact addition or edit to the README, or to the matching file in `rules/` or `docs/`, and apply it only after the user agrees.
- When implementing a specific feature, or a large feature with a lot of logic, propose a Markdown file for it in `docs/`, `rules/`, or any other related place in the project, and add that file only after the user agrees.

# Rules

- Project rules live in `rules/`. They override default behavior and must be followed exactly.
- Broader documentation lives in `docs/` and in other documentation files in the project. Follow those as well.

# Code

- No overengineering. Do not introduce a complex abstraction, wrapper, or extra layer the task does not need.
- Each file, type, and function has one purpose and keeps the code for that purpose together.
- A file, type, or function does not serve several features. Code for one feature lives in one place.
- Similar files and structures stay consistent. A new piece follows the shape of the existing ones.
- Use a plain, short name. A long chain of words usually means the design is doing too much. Avoid empty suffixes such as Manager, Handler, Helper, and Util.
- Name a query as a noun, a command as a verb, and a check as a question (`is`, `has`, `can`).
- Keep function bodies packed, with no blank lines inside them. Keep control flow shallow. Use an early return or a small helper when nesting gets deep.
- Let names and structure explain the code. Remove commented-out code. Write a comment only for a reason the code cannot show.
- Fail at the point of the problem. Do not hide an error and continue.
- Duplicate a few lines rather than add a shared wrapper for a single use. Extract shared code when the same behavior already exists in a second place, or when the project rules say to share it.

# Cleanup

- When you are Claude Code, at the end of every work session, remove all stray `.cc-writes` folders, and any `.claude` folders left empty by that.
