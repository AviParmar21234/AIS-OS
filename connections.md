# Connections

Registry of every system ParmarAI OS can reach. Populated by `/onboard` from Q4-Q7 answers; expanded as tools get wired in. `/audit` reads this to score the **Connections** layer.

> *Example below shows ParmarAI's actual tool inventory. If you forked this repo, overwrite with your own stack.*

| # | Domain | Tool | Mechanism | Auth | Last checked |
|---|---|---|---|---|---|
| 1 | Revenue / Financials | Stripe | not yet connected | — | — |
| 1 | Revenue / Financials | Google Sheets (ParmarAI revenue tracker) | not yet connected | — | — |
| 1 | Revenue / Financials | Zelle / Venmo | manual logging | — | — |
| 2 | Customer interactions | Gmail (primary business address) | not yet connected | — | — |
| 2 | Customer interactions | LinkedIn DMs | manual | — | — |
| 3 | Calendar | Google Calendar | not yet connected | — | — |
| 4 | Communication | Gmail | not yet connected | — | — |
| 4 | Communication | iMessage / WhatsApp | manual | — | — |
| 5 | Project / task tracking | _not centralized yet — target: Notion or Linear_ | not yet connected | — | — |
| 6 | Meeting intelligence | _planned — Granola or Otter for discovery calls_ | not yet connected | — | — |
| 7 | Knowledge / files | Google Drive (ParmarAI client folders) | not yet connected | — | — |
| 7 | Knowledge / files | Apple Notes | manual | — | — |

**Mechanism options:** `mcp` (MCP server), `script` (Python/Bash hitting an API, in `scripts/`), `export` (CSV/JSON dump pipeline), `key+ref` (`.env` key + `references/{tool}-api.md` guide), `manual` (no programmatic reach yet), `not yet connected`.

When you wire a new tool, also save `references/{tool}-api.md` capturing endpoints, auth flow, and common queries — researched-once-saved-forever.

---

## ParmarAI connection priorities (next to wire)

1. **Gmail** — discovery follow-ups, prospect comms, automated thank-yous after meetings.
2. **Google Calendar** — read prospect/client meeting context into `/new-client` and `/project-status`.
3. **Google Drive** — surface client folders into project context automatically.
4. **Stripe** — pull paid/unpaid invoice state into `/project-status` weekly updates.
5. **Granola** (or Otter) — auto-transcribe discovery calls so `/new-client` can pre-fill intake from the transcript.
