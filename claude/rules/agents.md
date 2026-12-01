# Agents and context

## Spawning

- Give every Agent call a `model`: `sonnet` for building, reviewing and testing, `haiku` for lookups,
  searches and web fetches. Inherit the session's model only for a hard design or debugging question.
- A brief ends with the report shape: at most 12 lines, the commit id, the result, what failed and why.
  No transcript, no diff, no file bodies.
- An agent in an isolated worktree works only under the directory it starts in: relative paths, no
  absolute paths into the main checkout.

## Context

- One task per session. When the task is done, or the status line leaves the green zone, write the
  handoff and continue in a fresh session from it.
- Screenshots and other images go to a file and to a subagent that compares them and answers in
  text. The orchestrating session reads an image only when the person asks.

## Tests

- While iterating, run the test file or module the change touches. Run the full suite once, before
  the commit.

## macOS

- In-place `sed` is `sed -i ''`. For multi-line edits use the Edit tool or a short script, not `sed`.
