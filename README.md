# /close — Session Close & Memory Skill

A Claude Code skill that scans a finished working session for things worth remembering, then proposes them to you one by one. Nothing gets saved unless you approve it.

By [Overseer Marketing](https://overseermarketing.com). Released under the [MIT License](LICENSE).

## What it does

At the end of a session, type `/close`. The skill reads the conversation and looks for five kinds of signals:

1. **Feedback** — moments where you corrected Claude's behavior, expressed a preference, or confirmed a non-obvious approach worked
2. **User knowledge** — new facts about who you are, how you work, what tools you use
3. **Project updates** — milestones, deadlines, client changes, decisions
4. **Reference info** — URLs, accounts, tools, contacts you'll want to find again
5. **Lessons learned** — process failures or workflow discoveries that should become standing rules

For each one, it drafts the full proposed memory file and shows it to you. You reply with `approve all`, `approve 1,3`, `edit 2`, or `skip 1`. Approved items get written. Skipped items get dropped.

## Why this is useful

Without something like this, every Claude Code session starts cold — Claude doesn't remember the last conversation. The auto-memory system in Claude Code is the bridge: it persists facts across sessions. But it only works if memories *get written*. Most people don't pause to add them. `/close` runs a structured sweep at the end of each session so the durable stuff actually lands in memory.

## Install

In any Claude Code session, run these two commands:

```
/plugin marketplace add overseer-marketing/claude-code-close
/plugin install close@overseer-skills
```

That's it. The skill is now available across all your projects.

**To invoke:** type `/close:close` for explicit invocation, or just describe what you want ("wrap up this session and save what's worth keeping") and Claude will trigger the skill automatically based on its description.

To update later:

```
/plugin marketplace update overseer-skills
```

## Setup required before first use

Unlike most skills, `/close` writes to files outside the skill itself. It needs three pieces of infrastructure to work fully. The skill will walk you through creating any that are missing on first run, but here's what to expect.

### 1. The memory directory and `MEMORY.md` index (required)

Claude Code stores per-project memory at:

```
~/.claude/projects/<project-id>/memory/
```

The `<project-id>` is auto-generated from the absolute path of the project's working directory (Claude Code does this for you). When you're in a project that has auto-memory enabled, the `MEMORY.md` index lives in that folder.

**Find your project's memory path:**
- The simplest way: ask Claude in any session — it sees the path in the system reminder when auto-memory is active.
- Or browse to `~/.claude/projects/` and look for the folder matching your project. The naming convention escapes path separators (e.g., `C:\Users\me\Code\my-project` becomes `C--Users-me-Code-my-project`).

**Initial `MEMORY.md` contents** (the index — no frontmatter):

```markdown
# Memory index

## User
<!-- entries about you, your role, working preferences -->

## Feedback
<!-- behavioral rules and corrections -->

## Project
<!-- ongoing work, deadlines, client status -->

## Reference
<!-- external URLs, accounts, tools, contacts -->
```

Each individual memory file goes alongside `MEMORY.md` in the same directory, with a filename like `feedback_skill_invocation.md` or `user_role.md`.

### 2. A lessons-learned file (optional)

If you want narrative incident logs — full write-ups of "we did X, it broke, here's how we fixed it" — pick a path inside your project. The skill defaults to:

```
<project-root>/resources/lessons-learned.md
```

But anywhere works. If you don't set this up, the skill will fold lesson-style observations into regular `feedback_*.md` memories instead.

### 3. An `## Operating Rules` section in `CLAUDE.md` (optional)

If your project has a `CLAUDE.md` (Claude's per-project instruction file), add an `## Operating Rules` section near the top. The skill writes one-line imperatives there — sharp directives that fire the right behavior without needing context.

Example:

```markdown
## Operating Rules

- **Skills must be invoked via the Skill tool, not paraphrased from reading the SKILL.md.** Paraphrasing produces wrong output and forces rewrites.
- **After /humanizer, manually scan for em dashes and "It's not X, it's Y" phrasing.** The generic humanizer misses these.
```

When `/close` finds a lesson worth distilling into a one-liner, it appends to this section.

## Use

At the end of any session where something worth remembering came up, run the skill. The skill will:

1. Tell you where it's looking (memory directory)
2. Scan the conversation
3. Draft proposed memories and present them as a numbered list
4. Wait for your approve/edit/skip decisions
5. Write the approved items and confirm

Typical run takes 30–60 seconds.

## When NOT to use it

- After a trivial session with nothing surprising — there's nothing to extract
- When you're in the middle of work and want to keep going — this is a closer, not a checkpoint
- For ephemeral state ("what was I working on?") — that's what conversation context is for

## What it won't save

- Code patterns, architecture, file paths — Claude can read those from the code
- Git history — `git log` is authoritative
- Debugging steps — the fix is in the commit
- Vague hunches — only concrete, actionable facts get through

## Recommended additions

`/close` intentionally stops at memory writes. What to do with the rest of the working tree depends on your setup, so it's left for you to wire up. Here are the additions we run in our own copy and recommend if your workflow matches.

### Git wrap-up step

If you work inside a git repo and finish sessions with a stable commit/push/PR rhythm, add a final step to `SKILL.md` that asks whether to wrap up the working tree. We use roughly this shape:

```markdown
### Step 6 — Working-tree wrap-up (optional, ask before doing anything)

After memory writes are complete, check whether there are uncommitted changes:

    git status --short

If the tree is dirty:
1. Show the user a summary of what changed (file list + short diff stat).
2. Propose a commit message based on the session's work.
3. Ask: "Commit + push? (yes / edit message / skip)"
4. On approval: stage, commit with the approved message, push to the tracking branch.
5. If the project uses pull requests, offer to open one with `gh pr create`.

If the tree is clean: skip silently.

Never force-push. Never commit without showing the message first. Skip this step entirely if `git rev-parse --is-inside-work-tree` fails.
```

The reason this isn't in the shipped skill: a public user's git setup is unknowable. They might not be in a repo, might use GitLab/Bitbucket, might have a hooks-heavy workflow, might not want Claude touching git at all. Memory writes are universal; git workflow isn't. So the recommendation is: fork or copy, then add the step that fits your setup.

### Other extensions worth considering

- **Auto-tag commits with the memory items written.** A line in the commit message like `Wrote 3 memories: feedback_X, project_Y, reference_Z` makes the link between session and memory state easy to trace later.
- **Drive/Notion/Obsidian sync.** If your project mirrors notes to an external store, add a step to push the new memory files there too.
- **Daily summary append.** Append a one-line entry to a daily log file (e.g., `journal/YYYY-MM-DD.md`) summarizing what the session covered — separate from the memory writes.

If you build one of these and it generalizes well, send a PR — happy to upstream useful additions.

### How to edit your local copy

- **Plugin install:** the cached copy lives at `~/.claude/plugins/cache/`. Edits there get overwritten on `/plugin marketplace update`. Better path: clone the repo, edit your fork, install from your fork.
- **Manual install:** edit `~/.claude/skills/close/SKILL.md` (or `C:\Users\<you>\.claude\skills\close\SKILL.md` on Windows) directly. Restart Claude Code to pick up changes.

## Manual install (alternative)

If you'd rather skip the plugin namespace and invoke the skill as a bare `/close` (no `close-plugin:` prefix), copy it into your skills folder directly:

```bash
git clone https://github.com/overseer-marketing/claude-code-close.git
cp -r claude-code-close/plugins/close/skills/close ~/.claude/skills/
```

On Windows: copy `plugins\close\skills\close\` into `C:\Users\<your-username>\.claude\skills\`.

Restart Claude Code. Type `/close` to invoke.

The plugin install path is recommended — it's one line and gives you `/plugin marketplace update` for upgrades. Manual install is here for users who prefer the bare invocation or want to fork and customize.

## Contributing

Issues and pull requests welcome at [github.com/overseer-marketing/claude-code-close](https://github.com/overseer-marketing/claude-code-close).

## License

MIT — see [LICENSE](LICENSE).
