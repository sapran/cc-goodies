# Handoff

Only if continuation is useful, or if asked.

**A handoff skill is reachable** — one whose description says it writes a session handoff
(e.g. `remember`) → invoke it. It owns its file format and location; do not hand-write its file.

**None is reachable** → draft the handoff in the conversation: current state, what is done,
what is next, open questions, and the branch and commit to resume from. Then ask where to keep
it. Write a file only after the user confirms the path; if a file already exists there, say so
and confirm again before replacing it. If the user wants no file, the draft in the conversation
is the handoff.
