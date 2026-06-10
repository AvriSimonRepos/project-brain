![project-brain banner](assets/banner.svg)

# project-brain

A Claude skill that gives any ongoing project a persistent "brain" — a `brain/` folder inside the project containing status, decisions, key facts, blockers, work log, and daily notes.

## Install

Clone into your Claude skills directory:

```
git clone https://github.com/AvriSimonRepos/project-brain.git
```

## How it works

When invoked, this skill loads a project's context (status + recent daily note + active blockers) so Claude can pick up where you left off. At the end of a session, it appends what happened, updates running logs, and bubbles new decisions/blockers to their dedicated files.

## Where brains live

Each project's brain lives inside that project's folder:

```
<project-folder>/
├── CLAUDE.md              ← Auto-loaded by Claude Code in this folder
└── brain/
    ├── status.md
    ├── key_facts.md
    ├── decisions.md
    ├── blockers.md
    ├── work_log.md
    └── daily/YYYY-MM-DD.md
```

## How to invoke

Phrases that load the skill:

- "load the brain for <project>"
- "open project brain"
- "what's the status on <project>?"
- "set up a brain in this folder"
- "update the brain with what we did today"
- "add a decision to the brain"
- "what did we decide about <topic>?"

## Periodic cleanup

Use the bundled `consolidate-memory` skill (Anthropic) to periodically clean up stale entries, merge duplicates, and prune the brain. This skill defers to that one for maintenance.

## Templates

The `templates/` folder contains starter files used during init mode. Edit them to change the default shape of new brains.

## Design references

Patterns borrowed from:

- Anthropic's official memory documentation and the `consolidate-memory` skill (file format conventions, cleanup pattern).
- `SpillwaveSolutions/project-memory` (4-file structure adapted for non-code projects).
- `coleam00/second-brain-starter` (daily notes layering, status file pattern).
- The convergent pattern observed across all popular Claude memory skills as of May 2026.
