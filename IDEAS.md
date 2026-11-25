# Pi Web fork ideas

## Product direction

- Redesign the frontend while keeping the fork maintainable and close to upstream.
- Improve the fork's built-in subagents rather than adding compatibility with the pi-subagents plugin:
  - Support OpenCode-style `x-session` session handling and metadata.
  - Let the orchestrator dynamically select a model for each subagent.
- Allow multiple favourite models instead of a single default model.

## Files

- Add a basic text editor for quick edits to files that are currently preview-only.
- Let users favourite folders (pin them under Files).
- Offer an option to hide dot-prefixed folders.

## Multi-session workspace

- View multiple sessions at once, starting with switchable tabs for independent sessions, pinning/renaming, and background activity indicators.
- Consider optional resizable split panes for comparing or monitoring sessions.
- Show a session's subagents in its view with task, status, output, and a way to inspect an agent transcript alongside the parent.
- Keep the workspace -> session -> subagent hierarchy clear so messages and activity are attributed to the right conversation.

## Agent work planning

- Add a simple Kanban board / to-do list for agent work.
- Tasks can be tackled automatically or manually; agents should ask the user for input when a task needs a decision or is blocked.
