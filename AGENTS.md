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

- Keep the code simple. Do not add an abstraction, wrapper, or extra layer the task does not need. Duplicate a few lines rather than share them for one use; extract shared code when the same behavior already exists in a second place, or when the project rules say to share it.
- Each file, type, and function has one purpose, and the code for one feature lives in one place. A new piece follows the shape of what is already there.
- Use a plain, short name. A query is a noun, a command is a verb, and a check is a question. Let the names and structure explain the code. Remove commented-out code, and write a comment only for a reason the code cannot show.
- Keep functions small and the control flow shallow. Fail at the point of the problem. Do not hide an error and continue.

# Cleanup

- When you are Claude Code, at the end of every work session, remove all stray `.cc-writes` folders, and any `.claude` folders left empty by that.
