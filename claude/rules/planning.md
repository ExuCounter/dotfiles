# Planning

When the person wants to plan something, or is unsure what they want, start with the
`agent-skills:interview-me` skill and run it until they confirm the statement of intent. An idea
that is already established goes to `anthropic-skills:grilling` instead. There: ask every open
decision; each question states the problem in one plain line, then a concrete example or two of
what it looks like in this change; letter the options with what each costs; end the round with
"Your picks, e.g. 1A 2B?".

From there, each phase is a step the person picks. When a phase ends, offer the next ones with a
recommendation, and wait for their pick before running it:

- `/spec` writes the spec.
- `/planning` breaks it into tasks, writing `tasks/plan.md` and `tasks/todo.md` in the worktree.
  `/tasks/` in `$(git rev-parse --git-common-dir)/info/exclude` keeps them local; add that line
  when missing.
- `/build` implements the next task; `/build auto` works through them. For a plan of more than ~3
  tasks, run each `/build` from this session in a fresh `general-purpose` subagent on `sonnet`,
  given the task's text, "tick it and commit", and the report shape from `agents.md`, one task
  after another.
- `/review` checks the change; `/ship` instead when it is risky.
- Commit when the person says.

A fresh session picks the work up by reading `tasks/plan.md` and `tasks/todo.md`, and ticks tasks
off as they land.
