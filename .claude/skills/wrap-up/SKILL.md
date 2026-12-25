---
name: wrap-up
description: Ends a work session on the oscilloscope project by saving its state to the docs and committing, so a new agent can continue without this conversation.
disable-model-invocation: true
---

# Wrap up a session

Test for every step: could an agent that never saw this conversation continue from the repo alone?

1. Go through the conversation and `git status`, and list what is not yet written down: results, measurements, failed attempts, decisions with their reasons, wiring changes, purchases, replies from sellers, unanswered questions.
2. Ask the owner, in one message, only about what you cannot know: how the hardware was left wired, and anything done away from the chat. Skip this if no hardware was touched.
3. Update the docs:
   - `docs/log.md`: add to today's entry, or create it at the top. Include what failed and why.
   - `docs/hardware.md`: new facts with their source, and the current wiring as a pin-to-pin table.
   - `docs/roadmap.md`: mark a stage done only if its "Done when" test was actually performed.
   - `CLAUDE.md`: rewrite "Current state", with exactly one **Next step** concrete enough to begin at once. Remove closed open items and add new ones.
   - `README.md`: the status line.
4. Check `git diff` for names, personal details, and inferred values presented as confirmed.
5. Commit everything as one line, `type: msg`, with no body or trailers. Commit unfinished code too, as `chore: wip ...`, and say in "Current state" what is broken. Do not push.
6. Tell the owner the next step and anything left unrecorded.
