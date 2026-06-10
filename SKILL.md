---
name: project-brain
description: Activate the persistent project brain for any ongoing project. Loads project context (status, decisions, key facts, blockers, recent daily logs), enables structured updates, and bootstraps new project brains. Use this skill whenever the user says "load brain", "project brain", "open brain", "load the brain for X", "set up a brain", "create a brain", "what's the status on X", "where are we on X", "what did we decide about X", "what's blocking us on Y", "update the brain", "log today", "add a decision", "add a blocker", "mark X done", or whenever working inside a folder that already contains a `brain/` subfolder. Works across all kinds of projects: fundraising, sales, marketing, engineering, side projects, anything ongoing. Layer this underneath role-specific skills: project-brain provides project state, role skills provide domain expertise.
---

# Project Brain

A persistent context system for any ongoing project. The "brain" is a `brain/` subfolder living inside each project's folder. It contains markdown files that Claude reads at session start and writes to during/after the session so context survives across conversations, agent spawns, and machines.

## When this skill applies

Activate when:

- The user says any of: "load brain", "open the brain", "project brain", "what's the status", "where are we on X", "what did we decide", "what's blocking us", "update the brain", "log this", "add a decision", "add a blocker", "mark X done".
- The user mentions an ongoing project by name and wants context (e.g., "where are we on Project X?").
- The user is working in a folder that contains a `brain/` subfolder.
- The user wants to set up a new project ("set up a brain for X", "make a brain in this folder", "start tracking project X").

## Brain location convention

The brain lives **inside the project's folder**, not in a central location. Each project owns its brain.

```
<project-folder>/
├── CLAUDE.md              ← Auto-loaded by Claude Code when this folder opens
└── brain/
    ├── status.md          ← Current state: what is this project, where are we, what's next
    ├── key_facts.md       ← Stable info: people, tools, accounts, conventions, links
    ├── decisions.md       ← Running decision log with rationale
    ├── blockers.md        ← Open questions, things waiting on others
    ├── work_log.md        ← Roll-up of completed work
    ├── daily/
    │   └── YYYY-MM-DD.md  ← One file per active session day
    └── archive/           ← Older daily notes, resolved blockers, anything aged-out
```

## Three modes

This skill operates in one of three modes per invocation. Pick the right one based on what the user said.

### Mode 1: Init (bootstrap a new brain)

Triggered by: "set up a brain", "start a brain for X", "create a project brain", "make a brain in this folder", or when the user wants to track a project that has no brain yet.

This mode behaves like Claude Code's `/init` command: study the existing folder first, propose a fitted brain, get user approval, then apply. It runs in five phases.

#### Phase A: Discover

Before asking the user anything beyond project identity:

1. Confirm the project name and the absolute path to the project folder. If the folder doesn't exist yet, ask where to create it (default: `C:\Users\<user>\Projects\<project-name>\`) and skip to Phase D: there's nothing on disk to discover.
2. Inventory the folder. List files at the root and one level deep. Classify by type: docs (`.md`, `.txt`), code, data, images, other.
3. Detect collisions:
   - Does `CLAUDE.md` already exist at the root?
   - Does a `brain/` folder already exist?
   - Note both; do not act yet. Resolve in Phase D.
4. Read project-descriptive files at the root: README, NOTES, OVERVIEW, PROJECT, ABOUT, any obviously-named docs.
5. Skim secondary docs in `docs/`, `notes/`, `drafts/` subfolders if present. Focus on anything that reads like project context.
6. Note conventions visible in the folder: naming patterns, dated filenames, existing structure that signals workflow.
7. Cap deep-reading at ~5 files to keep token usage reasonable. Anything else gets a one-line skim.

#### Phase B: Analyze

From discovery, build a mental model. For each brain file, identify what content the existing folder already provides:

- `status.md`: project description, current state, "next" list?
- `key_facts.md`: people, tools, URLs, conventions mentioned?
- `decisions.md`: any decisions already documented (ADRs, design notes)?
- `blockers.md`: open questions / TODOs / known blockers written down?
- `work_log.md`: a CHANGELOG, "done" list, anything completion-oriented?
- `daily/`: any dated notes that could be folded in?

Identify gaps where existing files don't cover a brain section.

#### Phase C: Clarify

Ask the user only what Phase B couldn't determine. Generate questions dynamically. Target ~95% confidence on the populated brain. Iterate if needed. Do not ask questions whose answers are already in the discovered files.

Examples:

- "README mentions Project X is in beta, but I can't tell if the current focus is the launch or the v0.4 features. Which is it?"
- "I see Sarah and Mike referenced. What are their roles on this?"
- "I didn't find any documented decisions. Are there any that aren't written down yet?"

#### Phase D: Propose

Before writing anything to disk, present a full proposal:

1. **Collision resolution plan** (if applicable):
   - `CLAUDE.md` exists: options are (a) merge brain instructions into the existing file, (b) move existing to `CLAUDE.md.bak` and write fresh, (c) abort.
   - `brain/` exists: options are (a) abort, (b) move existing to `brain.bak/` and write fresh, (c) skip Init (this brain is already set up).
2. **Drafts of the populated files**: `status.md`, `key_facts.md`, plus any pre-populated `decisions.md` / `blockers.md` / `work_log.md` entries inferred from existing docs.
3. **File mapping**: a short list of which existing files informed which brain files (e.g., "README.md → status.md one-liner; spec.md sections 2-3 → key_facts.md tools section").
4. **Final tree**: the folder layout that will result.

Err on the side of less-imported, more-confirmed. Only auto-include content that is clearly current and clearly correct. When in doubt, surface as a question in Phase C rather than pre-filling in Phase D.

Then ask: "OK to apply, or want to edit anything first?" The user can modify any draft before approval.

#### Phase E: Apply

Only after explicit user approval:

1. Resolve any collisions per the approved plan.
2. Create `brain/`, `brain/daily/`, and `brain/archive/`.
3. Copy templates from `<skills-folder>/project-brain/templates/` into `brain/`, renaming to remove the `.template` suffix.
4. Overwrite the templates with the approved drafts: `status.md`, `key_facts.md`, `decisions.md`, `blockers.md`, `work_log.md`.
5. Create today's daily note at `brain/daily/YYYY-MM-DD.md` from the daily-note template.
6. Write `CLAUDE.md` at the project root (or merge into the existing one, per Phase D decision).
7. Replace `{{PROJECT_NAME}}` and `{{TODAY}}` placeholders in every file with real values.
8. Show the user the final file tree as confirmation.

**Critical:** Never store credentials, API keys, passwords, OAuth tokens, or any secrets in any brain file. Brain files are plain text and should be safe to commit to version control.

### Mode 2: Load (orient at session start)

Triggered by: "load brain for X", "open the brain", "what's the status of X", "where are we on X", or any project-context query when a brain already exists.

Steps:

1. Find the project's brain. Try in order, stop at first hit:
   - If the user is working in a folder that contains `brain/`, use it.
   - If the user named a project, check the conventional path `C:\Users\<user>\Projects\<project-name>\brain\`. If it exists, use it silently (no need to confirm with the user).
   - Only if neither resolves: ask the user for the absolute path.
2. Read `brain/status.md` first. This is the "orient quickly" file.
3. Read the most recent file in `brain/daily/` (latest by filename; files sort naturally as YYYY-MM-DD).
4. Skim `brain/blockers.md` to surface open items.
5. Don't bulk-load everything: it wastes context. But DO load any of `decisions.md`, `key_facts.md`, or `work_log.md` when the user's question explicitly invokes them. Examples: "what did we decide about X" loads `decisions.md`; "who's working on this" or "what tools are we using" loads `key_facts.md`; "what got done last week" loads `work_log.md`.
6. Give the user a brief orient: "Here's where we are: [status snapshot]. Last activity [date]: [one-line summary]. Open blockers: [list]." Then ask what they want to work on.

### Mode 3: Update (log changes)

Triggered by: "log today", "update the brain", "add a decision", "add a blocker", "mark X done", "log this session", or implicitly at the end of a working session where the brain was loaded.

File-specific update rules:

- **status.md**: Update when current focus, phase, or top priorities change. Replace sections, don't endlessly append.
- **decisions.md**: Append new entries at the top. Format:
  ```
  ### YYYY-MM-DD: <Short decision title>
  - **Context:** Why this came up.
  - **Decision:** What we chose.
  - **Alternatives:** What we rejected and why.
  - **Trade-off:** What we give up by choosing this.
  ```
- **key_facts.md**: Update when stable facts change (new contact, new tool, changed URL). Replace specific entries; keep the file curated and short.
- **blockers.md**: Append active blockers at the top. Mark resolved ones with `~~strikethrough~~` and a resolution date. Move to "Recently resolved" section. Archive resolved items older than ~2 weeks.
- **work_log.md**: Append major completions at roughly weekly cadence. Don't log every micro-task; those go in daily notes.
- **daily/YYYY-MM-DD.md**: Today's note. If it doesn't exist for today, create it from the template. Append throughout the day.

## Session-end ritual

Claude has no automatic "session is ending" signal, so this ritual fires on either an explicit user signal or a proactive check.

**Explicit signals (always fire):** "I'm done", "wrap up", "logging off", "before you go", "log today", "let's call it", "end of session", "log this session".

**Proactive check (offer, don't force):** After roughly 5+ substantive turns of project work in which decisions were made or blockers came up, offer once: "Want me to log today's session to the daily note before we move on?" If the user declines, drop it and don't ask again that conversation.

Once triggered:

1. Write a concise daily entry to `brain/daily/YYYY-MM-DD.md` covering:
   - Focus of the session
   - What was actually done (bullets)
   - Any decisions made
   - Any blockers / questions raised
   - What's next
2. Bubble cross-cutting items to their dedicated files:
   - If a decision was made, also append to `decisions.md`.
   - If a blocker emerged, also append to `blockers.md`.
   - If the project's overall state shifted, update `status.md`.

This bubbling is what makes the brain searchable later: decisions don't get lost inside daily notes.

## Cleanup checklist

The brain accumulates cruft over time. When any of these conditions hold, surface it to the user and offer to clean up:

- Daily notes accumulate beyond ~30 active days. Suggest moving older daily notes to `brain/archive/daily/`, or rolling lasting takeaways into `work_log.md` and deleting the rest.
- `blockers.md` has many resolved entries cluttering active ones. Suggest moving items resolved more than ~2 weeks ago to `brain/archive/blockers-resolved.md`, or deleting them.
- `status.md` references relative dates ("next week", "Q4") that have passed. Suggest replacing them with absolute dates or removing them.
- The brain feels stale or hard to navigate. Suggest a pass that merges duplicates, fixes time references, and prunes anything no longer relevant.

In each case, ask before deleting or rewriting. The user is the source of truth on what to keep.

## File format conventions

- All dates: `YYYY-MM-DD` (sortable, filename-friendly).
- All log entries: dated.
- Bullets over tables (easier to edit by hand).
- 1-3 line entries unless the context genuinely warrants more.
- Always include URLs when referencing external resources.
- No credentials, ever.
- Use Markdown standard syntax (no proprietary extensions).

## Multi-project orientation

When the user references a project by name without a current folder open:

1. First check the conventional path `C:\Users\<user>\Projects\<project-name>\brain\`. If it exists, use it silently.
2. Only if it doesn't exist: ask for the absolute path. Suggest the default convention.
3. Optionally offer: "Want me to remember this project's location? I can save it in the global memory file."

When multiple brains exist across folders, do **not** try to load all of them at once. Load only the one the user is working on right now. If the user is comparing across projects, load the smallest set needed.

## When NOT to use this skill

- Pure information queries unrelated to a project ("what's the capital of France").
- One-off tasks with no ongoing context (single email draft, single LinkedIn post).
- Sub-agent tasks where the parent has already loaded the relevant brain context; sub-agents shouldn't re-load.
- Tasks better handled by a more specific role skill (e.g., a dedicated sales, marketing, or EA skill). Project-brain provides project-level context, not domain expertise.

## Composability with other skills

This skill is meant to **layer underneath** role-specific skills (e.g., sales, marketing, or EA skills). Pattern:

- Project-brain loads project state.
- The role skill provides domain expertise.
- Combined, they let Claude act as, say, "the marketing lead with full context on where the project stands."

When working on a project, invoke project-brain first to orient, then invoke the relevant role skill for the actual work.
