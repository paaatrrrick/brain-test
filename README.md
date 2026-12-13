# Company Brain Template

A starter template for a **self-updating internal knowledge base** built on [Mintlify](https://mintlify.com). It models how a mid-sized (25–200 person) technology startup works — onboarding, company direction, how each team operates, who does what, and shared resources — as a collection of Markdown files an AI agent can keep current.

## Structure

The site is organized into six tabs (see `docs.json`):

- **General** — Welcome / onboarding, Announcements, and Workday (recurring admin: PTO, expenses, benefits, IT).
- **Company Direction** — Overall strategy, then a page per department.
- **Departments** — How each team operates. One menu item ("tab layer") per team.
- **People** — Organized by department, then person: current work, past work, and protected performance reviews.
- **Resources** — Human Resources and Office Resources.
- **Archive** — Deprecated content, mirroring the tab structure. Pages are moved here, never deleted.

## How it stays current

`AGENTS.md` is the contract the self-updating agent follows. Key conventions:

- **Auto-merge safe** — changes apply without human review, so pages are only ever added to or moved to `Archive/`, never deleted.
- **`protected: true`** frontmatter marks human-owned pages (performance reviews, security runbooks, legal) the agent must not auto-edit.
- **`memory.md`** in each directory is the agent's scratchpad of conventions for that section (not published).

## Make it yours

Replace the placeholder content with your real information, or connect Slack / Notion / Linear / your codebase and let the agent populate it.

## Development

Install the [Mintlify CLI](https://www.npmjs.com/package/mint) and preview locally:

```bash
npm i -g mint
mint dev
```

View your local preview at `http://localhost:3000`.

Before pushing, check for broken internal links:

```bash
mint broken-links
```

## Publishing changes

Install the Mintlify GitHub app from your [dashboard](https://dashboard.mintlify.com/settings/organization/github-app). Changes deploy to production automatically after pushing to the default branch.
