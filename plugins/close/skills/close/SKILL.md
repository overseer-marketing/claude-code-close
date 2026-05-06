---
name: close
description: Session-closing skill. Scans the conversation for learnings, corrections,
  project updates, and process lessons. Proposes memory updates and CLAUDE.md additions.
  Interactive — the user approves each item before anything is written.
license: MIT
---

# /close — Session Close & Memory Extraction

> Run this at the end of any working session to capture what's worth keeping. Nothing is written without the user's approval.

---

## 0. PURPOSE

This skill turns session conversations into durable knowledge. It scans what was said and done, identifies facts that would help future sessions, and writes them to the right place: the memory system (for cross-session facts) or CLAUDE.md (for workflow standards and project process).

**When to run:** Any time a session is wrapping up — especially after:
- Client work or decisions
- A process failure or lesson learned
- Learning new information about a client, tool, or preference
- A correction to how Claude was working

**What it does NOT do:** Summarize the session for reading. This is not a recap — it extracts only what has lasting value.

---

## 1. EXTRACTION TARGETS

Scan the entire conversation for signals in these 5 categories:

### 1.1 Feedback
**What to look for:** Any moment the user corrected Claude's behavior, confirmed an approach, or expressed a preference.

Signals:
- "Don't do X" / "stop doing X" / "never do X"
- "No, not like that" / "wrong approach"
- "Yes, exactly" / "perfect, keep doing that"
- Accepting an unusual or non-obvious approach without pushback
- Repeating a preference that has come up before (signals it's not sticking)

Write to: `feedback_[topic].md`

Body format:
```
Lead with the rule itself.

**Why:** [reason the user gave, or incident that caused it]
**How to apply:** [when this guidance kicks in, edge cases]
```

### 1.2 User Knowledge
**What to look for:** New information about the user as a person, professional, or collaborator.

Signals:
- New roles, responsibilities, or projects the user is taking on
- Expertise areas confirmed or revealed ("I've been doing this for X years")
- Communication preferences ("just give me the short version")
- Tools the user uses or avoids
- Working style insights (how they like to review, what level of detail they want)

Write to: `user_[topic].md`

### 1.3 Project Updates
**What to look for:** Changes to client relationships, business status, deadlines, or decisions made this session.

Signals:
- Client contract updates, revenue changes, or churn signals
- Completed milestones or deliverables ("Post 01 is done")
- Upcoming deadlines or scheduled work
- Decisions made about how to handle a client or project
- New clients, lost clients, or scope changes

Write to: `project_[topic].md`

Body format:
```
Lead with the fact or decision.

**Why:** [motivation — constraint, deadline, stakeholder ask]
**How to apply:** [how this should shape future suggestions]
```

Always convert relative dates ("next Thursday", "in two weeks") to absolute dates using the current date from context.

### 1.4 Reference Information
**What to look for:** External URLs, accounts, tools, or contacts mentioned that are worth finding again.

Signals:
- Specific URLs, dashboards, or portals referenced
- External tool accounts or credentials discussed
- Key contacts (names, emails, roles) relevant to ongoing work
- External resources that were useful (docs, APIs, platforms)

Write to: `reference_[topic].md`

### 1.5 Lessons Learned (dual-write — optional)
**What to look for:** Process failures, workflow discoveries, or "don't do this again" patterns that should become project standards — not just personal preferences.

Signals:
- A wrong approach that caused rework (e.g., "wrote it manually instead of using the skill")
- A discovered shortcut or better workflow
- A tool that didn't work as expected
- Any pattern that would help the next person working in this project

Write to **both files** (only if the user has set them up — see `## 7. SETUP REQUIRED`):
- **`resources/lessons-learned.md`** (or whatever the user has chosen as their lessons file) — full narrative under a new `## ` heading (Issue / What Went Wrong / Resolution / Action Items)
- **`CLAUDE.md` `## Operating Rules`** — one-line imperative distilled from the lesson, sharp enough to fire the behavior without the surrounding context

If the user has not set up these files, fall back to a single `feedback_[topic].md` memory entry.

---

## 2. WHAT NOT TO CAPTURE

Do not propose saving:
- Code patterns, file structures, or architecture — read the code
- Git history or recent changes — `git log` is authoritative
- Debugging steps or fix recipes — the fix is in the code; commit message has context
- Anything already documented in CLAUDE.md
- Ephemeral task state ("currently working on X") — only save if it's a milestone
- Vague observations ("this could be cleaner") — only save concrete, actionable facts
- Low-confidence hunches — only save what was clearly stated or confirmed

---

## 3. MEMORY TYPE REFERENCE

Each memory file uses this frontmatter:

```markdown
---
name: [short descriptive name]
description: [one-line description — used to decide relevance, so be specific]
type: [feedback | user | project | reference]
---
```

**Filename conventions:**
- `feedback_[topic].md` — e.g., `feedback_negative_parallelism.md`
- `user_[topic].md` — e.g., `user_role.md`
- `project_[topic].md` — e.g., `project_blog_calendar_progress.md`
- `reference_[topic].md` — e.g., `reference_stripe_accounts.md`

**MEMORY.md index entry format (one line, under ~150 characters):**
```
- [Title](filename.md) — one-line hook
```

---

## 4. EXECUTION PROTOCOL

### Step 1 — Locate the memory directory
Claude Code stores per-project memory at `~/.claude/projects/<project-id>/memory/`. The exact `<project-id>` is generated from the project's working directory and is provided in the system reminder when the project's auto-memory is active. Find it once and use the same path for the rest of the session.

If no `MEMORY.md` exists yet, this is a first run — see `## 7. SETUP REQUIRED` below before proceeding.

### Step 2 — Scan
Read the full conversation. Identify all signals from the 5 extraction categories in Section 1.

Then read the current state of:
- `MEMORY.md` (the index)
- Any individual memory files that appear relevant to what you found
- The lessons-learned file (if the user has set one up)
- The `## Operating Rules` section of `CLAUDE.md` (if the user has set one up)

This prevents proposing duplicates of facts that are already captured.

### Step 3 — Draft
For each signal, draft the full content of the proposed memory file (or CLAUDE.md addition). Write the complete frontmatter and body — ready to write as-is if approved.

If nothing meaningful was found: say "No new items to capture from this session" and stop.

### Step 4 — Present
Present all proposed items to the user as a numbered list. For each item show:
- The category (Feedback / User / Project / Reference / Lesson Learned)
- The proposed filename (for memory items)
- The full proposed content (collapsed or shown inline)
- Whether it's a new file or an update to an existing one

Ask the user to respond with the number(s) to approve, edit, or skip.

Example format:
```
Here's what I found worth saving from this session:

**1. [Feedback] feedback_skill_invocation.md** (NEW)
> [full proposed content]

**2. [Project] project_client_status.md** (UPDATE to existing)
> [proposed addition]

**3. [Lesson] resources/lessons-learned.md + CLAUDE.md Operating Rules** (NEW — dual-write)
> [full narrative for lessons-learned.md]
> [one-line imperative for CLAUDE.md Operating Rules]

Reply with: approve all / approve 1,3 / edit 2 / skip 1 / etc.
```

### Step 5 — Write
For each approved item:

**Memory file (new):**
1. Write the file to `~/.claude/projects/<project-id>/memory/[filename].md`
2. Add one-line entry to `MEMORY.md` under the appropriate conceptual group

**Memory file (update):**
1. Read the existing file
2. Edit it to incorporate the new information
3. Update the `description` frontmatter field if needed
4. Update the MEMORY.md index line if the hook needs refreshing

**Lesson learned (dual-write):**
1. Read the lessons-learned file — append the new `## ` block at the bottom (Issue / What Went Wrong / Resolution / Action Items format).
2. Read `CLAUDE.md` — append the one-line imperative as a new bullet under `## Operating Rules`.
3. Both writes must succeed — a narrative without a CLAUDE.md rule is a memo no one reads; a CLAUDE.md rule without a narrative is a directive no one can revisit.

If the user provides edits to an item, write the edited version, not the original draft.

### Step 6 — Confirm
After all writes are complete, output:

```
Session closed. Here's what was saved:

✓ [filename.md] — [one-line description]
✓ [filename.md] — [one-line description]
✓ CLAUDE.md updated — [section name]

Skipped: [item] — [reason if given]

Memory is up to date. Ready to close.
```

---

## 5. DUPLICATE CHECK PROTOCOL

Before proposing any item:

1. Read `MEMORY.md` — does an entry already cover this fact?
2. If yes, read that file — is it accurate, or does it need an update?
   - If accurate and complete: do not propose it again
   - If stale or incomplete: propose an update, not a new file
3. For lessons learned: scan the lessons-learned file for an existing `## ` entry on the same topic, AND scan CLAUDE.md `## Operating Rules` for a duplicate one-liner. Either match → propose an update, not a new entry.

Stale memory (wrong facts, outdated dates, superseded decisions) should be updated or removed — flag this to the user if found.

---

## 6. LESSONS LEARNED UPDATE PROTOCOL

Lessons are dual-written: full narrative to the lessons-learned file, one-line imperative to CLAUDE.md `## Operating Rules`.

**Full narrative format (lessons-learned file):**

```markdown
## [Short Title] ([Month Year])

**Issue:** [One sentence describing what went wrong or what was discovered]

**What Went Wrong:**
- [Bullet points explaining the failure or the gap]

**Resolution:** [What the correct approach is]

**Action Items:**
- [Concrete rules going forward]
```

**One-line imperative format (CLAUDE.md `## Operating Rules`):**

```markdown
- **[Sharp imperative phrase].** [Brief consequence or reason — one clause max.]
```

The CLAUDE.md one-liner must work standalone — it has to fire the right behavior even if the reader never opens the narrative file. Use bold on the directive itself.

**Boundaries:** Do not edit other CLAUDE.md sections unless the user explicitly asks.

---

## 7. SETUP REQUIRED (FIRST-TIME USERS)

This skill expects three things to exist. If any are missing, propose creating them on first run before doing anything else.

### 7.1 The memory directory and MEMORY.md index

Path: `~/.claude/projects/<project-id>/memory/MEMORY.md`

Initial content (no frontmatter — `MEMORY.md` is an index, not a memory):

```markdown
# Memory index

## User
<!-- entries about the user's role, preferences, working style -->

## Feedback
<!-- behavioral rules and corrections -->

## Project
<!-- ongoing work, deadlines, client status -->

## Reference
<!-- external URLs, accounts, tools, contacts -->
```

### 7.2 The lessons-learned file (optional but recommended)

Path: typically `<project-root>/resources/lessons-learned.md` — but the user can choose any path.

Initial content:

```markdown
# Lessons Learned

> Narrative log of process failures, workflow discoveries, and "don't do this again" moments.
> Each entry is a `## ` heading with Issue / What Went Wrong / Resolution / Action Items.
```

### 7.3 The Operating Rules section in CLAUDE.md (optional but recommended)

If the user maintains a `CLAUDE.md` in their project, propose adding (or confirming) an `## Operating Rules` section near the top, with sharp one-line imperatives. Each rule should fire the right behavior on its own — no narrative required to act on it.

---

## 8. OUTPUT FORMAT RULES

- Present proposed items clearly, with full content visible — the user should not have to ask "what exactly would be written"
- Do not write anything without explicit approval
- If the user says "approve all," write all items without asking again
- If the user says "skip" or "no" on an item, do not write it and do not re-propose it
- If an edit is requested, show the edited version before writing and confirm
- Keep the confirmation message (Step 6) tight — one line per item written

---

## 9. EDGE CASES

**Nothing to save:** "Scanned the session — nothing new worth capturing. All findings are already in memory or CLAUDE.md, or don't meet the threshold for durable storage."

**All items already exist:** "The following items were already in memory and are still accurate: [list]. Nothing new to write."

**Stale memory found (unrelated to session):** Flag it separately: "While scanning, I noticed [memory file] may be stale — [what changed]. Want me to update it?"

**Conflicting facts:** If something in the session contradicts existing memory, flag it explicitly: "The session suggests [X], but memory currently says [Y]. Which is correct?"

**No memory directory yet:** Walk the user through `## 7. SETUP REQUIRED` before scanning. Do not write to a directory that doesn't exist.
