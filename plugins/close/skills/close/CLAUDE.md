# Notes for Claude — /close skill

These rules apply when the user invokes `/close` or asks you to wrap up a session.

## Operating rules

- **`/close` is interactive.** Always present each proposed memory in batches and wait for explicit approval before writing. Never write silently. The user must see the full content of every file before it lands.

- **Don't save trivia or ephemeral session state.** Only durable facts — preferences, project decisions, references, lessons learned. If you're not sure something is worth keeping, err on the side of *not proposing* it. Memory clutter is worse than missing memory.

- **When in doubt, propose; don't write.** If a piece of information is borderline, include it in the proposal list with a note. Let the user decide. Do not silently skip things you noticed.

- **First-time setup walks before it runs.** If `MEMORY.md` doesn't exist yet at the user's project memory directory, walk them through `## 7. SETUP REQUIRED` in `SKILL.md` before doing anything else. Don't write to a directory that doesn't exist.

- **Always check for duplicates before proposing.** Read `MEMORY.md` and any existing memory files that touch the same topic. If a memory already covers a fact, propose an update — not a new file.

- **Convert relative dates to absolute dates.** "Next Thursday" or "in two weeks" should become a specific YYYY-MM-DD before writing. Memory persists; relative dates rot.

## When the user is new

If the user has never run `/close` before, the README.md in this folder explains the skill and the setup it needs. Point them there if they're confused about the memory directory or what gets saved where.
