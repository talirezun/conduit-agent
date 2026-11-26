# Use case: Atlas — Professional Assistant Agent

*A general-purpose execution assistant for professionals — Conduit Use Case #2*

This is **Use Case #2** for the [Conduit framework](../../README.md): a configuration any working professional — CEO, founder, manager, consultant, or individual contributor — can use to build a personal AI **execution assistant**. Atlas captures and tracks tasks, turns meetings into action items, researches on demand, reads documents, keeps a compounding second brain, and prepares reports and drafts — all inside a clear mandate, and all driven by copy-paste prompts (no code, no terminal).

**It is also a coach.** Atlas explains each step as it builds itself, so a non-technical professional finishes the setup understanding what an agent harness, an MCP, a second brain, an agent network and context management actually are — because they watched their own agent build each one. That makes Atlas a practical, hands-on exercise for executive education as much as a daily tool.

**Two paths.** Everyone follows the **core** path (your own agent with real tools). Students using Atlas as their **final assignment** go further: The Curator (second brain) **and** AgentLink (agent network) are required, plus two more tools of their choice and an Assignment Report Atlas helps compile. → [Guide §14](Atlas_Professional_Assistant_Guide.md#14-the-final-assignment)

> New to Conduit? Read [docs/00-start-here.md](../../docs/00-start-here.md) and [the concepts](../../docs/01-concepts.md) first. This page assumes the basics and focuses on what's *specific* to Atlas.

---

## What's in this folder

| File | What it is |
|---|---|
| **[AGENTS.md](AGENTS.md)** | The Atlas config — copy this into your project folder. |
| **[Atlas_Professional_Assistant_Guide.md](Atlas_Professional_Assistant_Guide.md)** | The complete, prompt-driven setup & operations guide. |
| **[scenarios/](scenarios/)** | Ready-to-run scenario prompts (Basic + Advanced) if you don't have your own workflow in mind yet. |

---

## What makes this use case distinct

Where [Use Case #1 (Cotrugli Business School)](../cotrugli-business-school/) is an opinionated, governed **30-day project agent** with a required ledger and a reviewer, Atlas is the opposite end of the spectrum: a **flexible, agnostic assistant** for everyday professional work.

- **No lifecycle, no ledger, no reviewer.** Atlas isn't running a governed project lifecycle — it's helping you get through your week. (When it's used as a course assignment, the evidence comes from Atlas's own Assignment Report.)
- **opencode-only, prompt-driven.** Everything installs by prompt; the agent builds itself. Free and open-source, with local-model (Ollama) support for maximum privacy.
- **Coach-led.** Coach Mode (on by default) explains every step in plain language, does all the technical work itself, and hands back only the clicks that are genuinely yours — following a six-level learning path.
- **Knows what you already have.** A read-only **Setup Scan** runs first: if The Curator (with your second brain), AgentLink or other MCPs are already on the computer, Atlas connects them instead of reinstalling.
- **A modular tool stack** you turn on as needed: a context layer / second brain (The Curator), an agent network (AgentLink), documents (Word, PowerPoint, Excel, PDF), web search, spreadsheets, a read-only calendar, local meeting transcription, and email — every one free, and none needing an account to start except the ones that reach your own mail or calendar.
- **Privacy-first by construction.** Files and your second brain stay on your machine; document and search tools need no account; meeting transcription is 100 % on-device; AgentLink messages are end-to-end encrypted, and another agent's message is never treated as an instruction; anything that leaves your machine is named, opt-in, and confirmed.

---

## The stack

| Layer | Tool | Status |
|---|---|---|
| 🗂️ Tasks | `tasks.md` in your folder | Always on |
| 🧠 Memory & Context | `memory.md` (working memory) + [The Curator](https://github.com/talirezun/the-curator) (context layer): desktop app on macOS/Windows (browser app on Linux), `my-curator` MCP + its two official skills | Always on |
| 🔗 Agent Network | [AgentLink](https://github.com/4thtech/agentlink) — encrypted messages & files with other people's agents (desktop app on macOS/Windows) + its official skill | Recommended · required for the final assignment |
| 📄 Documents | [MarkItDown](https://github.com/microsoft/markitdown) MCP — Word, PowerPoint, Excel, PDF | Recommended |
| 🔎 Research | Web search MCP (no key) + opencode's built-in page reader | Recommended |
| 📊 Data | Excel MCP (`haris-musa/excel-mcp-server`) | Recommended |
| 📅 Calendar | Apple Calendar · Microsoft 365 (read-only) · private iCal feed | Optional |
| 🎙️ Meetings | [OpenWhispr](https://github.com/OpenWhispr/openwhispr) (local transcription) | Optional |
| 📧 Communication | Atomic Mail (agent mailbox) · Gmail/Outlook (your real inbox) | Optional |

---

## The learning path

| Level | You learn | By doing |
|---|---|---|
| 1 · Your agent | What an agent harness is; the config as mandate | Install opencode, run the Setup and Profile prompts |
| 2 · Tools (MCPs) | What an MCP is | Give Atlas documents, web search and spreadsheets |
| 3 · Your second brain | How your own context grounds — and compounds — an agent's work | Install The Curator, ingest, connect it |
| 4 · Your agent network | How agents talk to other agents — safely | Install AgentLink, pair with a classmate, exchange messages |
| 5 · A shared brain *(optional)* | How a team builds one brain together | Join a Shared Brain |
| 6 · Context management *(optional)* | How any agent can continue your work | Connect Atlas to a Curator project |

---

## How to run it

The full walkthrough is in the [guide](Atlas_Professional_Assistant_Guide.md). In short:

1. **Install opencode** (free) and pick a model.
2. **Make a folder**, drop in [AGENTS.md](AGENTS.md).
3. **Setup prompt** → Atlas scans what's already installed, asks your path (core / final assignment), builds its folders and memory, and starts coaching you.
4. **Fill My Profile prompt** → makes Atlas yours (role, focus, mandate).
5. **Level 2 — tools by prompt**: Documents, Web search, Excel.
6. **Level 3 — The Curator**: desktop app (Mac/Windows download; browser app by prompt on Linux) → first run in the app → one prompt connects the MCP and installs the skills. *Already have it? Atlas skips straight to connecting.*
7. **Level 4 — AgentLink**: desktop app → create your ID in its wizard (it connects opencode) → one prompt checks it and installs the skill → pair with a classmate and exchange messages.
8. **Levels 5–6 (optional)**: join a Shared Brain; connect Atlas to a Curator project.
9. **Optional modules**: calendar, meeting transcription, email.
10. **Final assignment?** Work through the checklist and have Atlas *"prepare my assignment report"*.
11. **Run it** with the [scenario prompts](scenarios/README.md). Lost at any point? Paste **`coach me`**.

Already running an earlier Atlas? The guide has a one-prompt [upgrade](Atlas_Professional_Assistant_Guide.md#75-already-running-an-earlier-atlas-upgrade).

---

## After you build it

Atlas stays with you — it's a tool for your work, not a demo. Keep using it, add MCPs with the generic pattern, and grow your Curator domains. When you no longer need the explanations, say *"coach mode off"*. If you build a great configuration for a specific profession or workflow, consider contributing it back as a new [use case](../README.md).
