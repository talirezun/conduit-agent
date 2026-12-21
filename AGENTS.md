# AGENTS.md

Instructions for agent tools that read AGENTS.md (Antigravity, Codex, opencode, Cursor). Claude Code reads CLAUDE.md, which carries the same block.

## Working state

This repository's working state lives in The Curator (project `projects/conduit`, see
`.curator-project`). Make your first action of every session, before you read code or run
anything, a call to the my-curator MCP tool `get_project_context` with project "conduit",
and call it again when the user says continue or resume. Follow the agent instructions it
returns: they say how to read the brief and handoff and how to save. If the my-curator
tools are missing, tell the user to open The Curator: Setup › Connect your AI agent.

---

# Conduit — project guide for Claude

> This file is **local only** — it is gitignored and must never be committed. The repo is
> open-source; keep working notes, private context, and anything unpolished here, not in the
> tracked files.
