---
name: project-status
description: Use Friday afternoons to generate Monday-morning client status update emails for every active ParmarAI engagement. Reads the project tracker, the week's decisions log, and any client folder updates. Outputs one short status email per active project. Trigger phrases — "status update", "weekly status", "client updates", "Friday rollup".
---

## What this skill does

Generates a short, clean weekly status email for each active ParmarAI client. Same structure every time. Reads the project tracker so Avi doesn't have to re-summarize work he already logged. Stops the "I'll send updates Monday morning" lie (which becomes Tuesday lunch, which becomes silence).

**One run = N status emails (one per active project) + an internal weekly summary.** Nothing sent.

## When NOT to run this

- Before any active client work exists — there's no input.
- For paused or completed projects — they're already covered in the kill-switch policy or post-launch support window.
- Mid-week — this is a Friday-afternoon ritual. Mid-week status pings are different (call them out-of-band updates, not status reports).

## Inputs

The skill reads:

1. `parmarai/project-tracker.md` — list of active projects, status, last week's commitments, this week's deliverables
2. `decisions/log.md` — entries from the past 7 days that touched a client
3. `parmarai/clients/{slug}-brief.md` for each active slug — confirms contact name + business name
4. Optional: user can paste raw notes from the week to supplement

If `parmarai/project-tracker.md` doesn't exist or has no active rows, exit with:

> *"No active projects in the tracker. Either nothing's in flight (good — go close a new client), or the tracker is stale. Open `parmarai/project-tracker.md` to update."*

## Execution

### Step 1 — Read the tracker, list active projects

For each row marked `active`, collect:
- Slug
- Business name + first name
- Current phase (Discovery, Design, Build, Review, Launch, Post-launch)
- Last week's commitment (what Avi told them he'd do)
- This week's progress (what got done, anchored to that commitment)
- Next week's commitment (what Avi will do next)
- Any blockers waiting on the client

Surface this to the user as a one-screen recap:

```
Active projects this Friday: {count}
- {Business 1} — Phase: {phase} | Last week: {commitment} | This week: {progress} | Blocked on client: {Y/N}
- {Business 2} — ...
- {Business 3} — ...

Look right? Anything to add or correct before I draft updates?
```

If anything's wrong, let user correct. Otherwise proceed.

### Step 2 — Draft one email per project

Use this structure for each. Avi's voice — short sentences, no em dashes, no fluff.

```
Subject: ParmarAI weekly — {business name} — Week of {Monday's date}

Hi {first name},

Quick week update.

**What got done this week:**
- {Specific deliverable 1}
- {Specific deliverable 2}
- {Specific deliverable 3}

**What's next week:**
- {Specific commitment 1}
- {Specific commitment 2}

{If blockers, this block; else omit:}
**I need from you:**
- {Specific ask} — by {date}

We're on track for {next milestone} by {date}.

— Avi
ParmarAI
```

**Style enforcement:**
- "What got done" = verb-led bullets, concrete artifacts. Not "made progress on" — actual things.
- "What's next" = 1-2 commitments only. Don't promise five things you can't deliver.
- "I need from you" = appears only if there's a real blocker. Otherwise omit. Never invent a blocker for politeness.
- No "circling back," "checking in," "just wanted to," or "as discussed."

### Step 3 — Draft the internal weekly summary

Single doc (not an email — for Avi only) summarizing the week across all clients. Write to `parmarai/clients/_weekly-summaries/{YYYY-MM-DD}-friday.md`. Sections:

- **Wins** — what shipped this week, across all clients.
- **At-risk** — anything slipping. Why. What to do.
- **Blockers on clients** — who owes what, by when. List for follow-up.
- **Capacity check** — how many active projects vs. ideal load (default ideal = 3 concurrent).
- **Next week's biggest risk** — one named thing.
- **One question to bring to `/level-up`** — a manual task this week that bugged Avi. Seed for Friday's automation interview.

### Step 4 — Log + close

Append to `decisions/log.md`:

```
## {YYYY-MM-DD} — Weekly status rollup
- Active projects: {count}
- Status emails drafted for: {client list}
- Internal summary: parmarai/clients/_weekly-summaries/{YYYY-MM-DD}-friday.md
- /level-up candidate: {one-line description}
```

Print a close:

```
✓ {N} status emails drafted (in chat above and in parmarai/clients/_drafts/{date}/)
✓ Internal weekly summary: parmarai/clients/_weekly-summaries/{date}-friday.md
✓ Logged to decisions/log.md

Next: review + send the emails Monday morning. Run /level-up on the candidate above when you have 15 minutes.
```

Each individual email is also saved to `parmarai/clients/_drafts/{YYYY-MM-DD}/{slug}-status.md` so Avi can edit, paste into Gmail, and have a record.

## Critical implementation rules

1. **Read the tracker. Don't invent progress.** If a row is incomplete, ask Avi to fill it before drafting the email.
2. **One project = one email.** No multi-client mega-updates.
3. **Don't auto-send.** Drafts only. Avi reviews and sends Monday morning.
4. **No fluff phrases.** Banned: "circling back," "checking in," "just wanted to," "as discussed," "wanted to give you a quick update on" (already said in subject line).
5. **Blocker section only if blocker exists.** Don't pad.
6. **Same structure every week.** Predictability is the point — the client learns what to expect.
7. **Internal summary feeds `/level-up`.** Always end with one question seed.

## Verification (for the implementer)

- **Empty tracker test:** run with no active projects. Expected: exits cheerfully, points at the tracker.
- **Voice test:** generated emails contain no banned fluff phrases, lead with concrete deliverables, omit the blocker block when no blocker exists.
- **`/level-up` seed test:** every internal summary ends with a named candidate for the Friday automation interview.
