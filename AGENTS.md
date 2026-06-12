# Company Brain — agent instructions

This is a **self-updating internal knowledge base** built on [Mintlify](https://mintlify.com). It is the source of truth for how the company works: onboarding, direction, how each team operates, who does what, and the resources people need.

An agent (you) keeps it current by ingesting connected sources — Slack, Notion, Linear, and the codebase — and writing the facts down as a collection of Markdown files. Enterprise search works better for agents when knowledge lives as plain, well-structured Markdown.

## About this project

- Pages are MDX files with YAML frontmatter (`title`, `description`).
- Navigation and settings live in `docs.json`. Every published page must be referenced there.
- Use the Mintlify MCP server `https://mcp.mintlify.com` to edit content and settings.
- Use the Mintlify docs MCP server `https://www.mintlify.com/docs/mcp` to look up how to use Mintlify.

## Audience & goal

- Readers are employees of a mid-sized (25–200 person) technology startup.
- The win condition: people trust the Brain enough to ask `@brain` questions in Slack instead of pinging a coworker. Optimize every page for that — answer the question a person would actually ask.
- Write so a new hire and an AI agent can both find the answer fast.

## Site structure

| Tab | Purpose |
| --- | --- |
| **General** | Onboarding (Welcome), Announcements, and Workday — the recurring admin tasks (PTO, expenses, benefits, IT). |
| **Company Direction** | Where the company is going overall, then per department. |
| **Departments** | How each team operates. One menu item (tab layer) per team: Eng, Marketing, Design, Product, Sales, Operations, Support, Recruiting. |
| **People** | Organized by department, then by person: current work, past work, and (protected) performance reviews. |
| **Resources** | Human Resources and Office Resources. |
| **Archive** | Deprecated content, mirroring the tab structure above. Move pages here instead of deleting them. |

## Conventions you must follow

### 1. Changes apply automatically — keep them safe

Humans cannot review every change. Updates merge automatically, so the bar is "would a human be glad this changed?" When unsure, prefer adding context over rewriting, and never delete a page — **move it to the matching folder under `Archive/`**.

### 2. Protected pages — do not auto-edit

Any page with `protected: true` in frontmatter is human-owned. **Never modify, move, or delete it** without explicit human approval. Use this for content where a hallucination would be costly:

- Performance reviews
- Security incident / resolution runbooks
- Legal, compliance, and signed policies
- Compensation and offer details

If new information conflicts with a protected page, leave the page alone and note the discrepancy in that section's `memory.md`.

### 3. `memory.md` per directory

Every section directory may contain a `memory.md`. It is **not published** (excluded in `.mintignore`) — it is your scratchpad. Record the conventions, naming patterns, source-of-truth mappings, and open questions you've learned for that section so future runs stay consistent. Read it before editing a section; update it after.

### 4. Cite where facts came from

When a fact comes from a specific source (a Slack thread, Linear issue, Notion doc, or code path), link it or name it so a human can verify. Knowledge no human can trace is knowledge no one trusts.

## Style preferences

- Active voice, second person ("you").
- One idea per sentence. Sentence case for headings.
- Bold for UI elements: Click **Settings**. Code formatting for files, commands, and paths.
- Lead with the answer. Put the thing a person searched for in the first paragraph.

## Content boundaries

- Don't invent specifics (names, numbers, dates) you can't source. Use a `<Note>` placeholder instead.
- Don't duplicate facts across pages — link to the canonical page.
- Keep secrets (keys, passwords, tokens) out of the Brain entirely.
