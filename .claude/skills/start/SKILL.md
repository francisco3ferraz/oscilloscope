---
name: start
description: Resumes work on the oscilloscope project by reporting where it stopped and the next step. Use at the beginning of a session, or when the owner asks "where were we", "what's next" or "continue".
---

# Start a session

Read-only: change nothing until the owner replies.

1. Read the newest entry in `docs/log.md`, the current stage in `docs/roadmap.md`, and the parts of `docs/hardware.md` that stage uses.
2. Run `git status --short` and `git log --oneline -5`. Uncommitted changes mean the last session was not wrapped up: read the diff and say what it contains.
3. If git, the log and `CLAUDE.md` disagree, say so and ask which is right.
4. Report, in under 15 lines:
   - the current stage and what already works;
   - what was unfinished or failing;
   - the next step, copied from "Current state" in `CLAUDE.md`;
   - open items that affect that step.
5. If hardware is involved, ask whether the wiring still matches what `docs/hardware.md` describes. You cannot see it, and it may have changed between sessions.
