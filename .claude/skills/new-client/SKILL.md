---
name: new-client
description: Use after every ParmarAI discovery call with a prospect. Walks the user through the discovery intake, captures answers into a structured brief, and drafts a scope summary the prospect can react to before a proposal is built. Trigger phrases — "new client", "discovery call", "I just got off a call with a prospect", "draft a scope from my notes".
---

## What this skill does

Turns a freshly-finished discovery call into a structured client brief and a one-page scope summary the prospect can react to within 24 hours. Stops the "spend three days writing a proposal for someone who isn't ready" failure mode.

**One run = one brief + one scope draft + a follow-up email draft.** Nothing sent. Avi reviews, sends.

## When NOT to run this

- Before a discovery call has happened — there's no input. Just open `parmarai/discovery-intake.md` and read the questions.
- For an existing client adding more scope — use `/proposal` instead. New-client is for cold-to-discovery, not delivery upsells.
- For non-ParmarAI conversations (job interviews, networking, etc.).

## Inputs

The skill reads, in order of preference:

1. **User pastes a transcript** (Granola / Otter / manual notes) — best signal.
2. **User pastes bullet notes from the call.**
3. **User answers questions live** — slowest path; only if no notes exist.

If a transcript is provided, parse for the intake answers first. Only ask the user about gaps.

## Execution

### Step 1 — Get the input

Ask: *"Drop the transcript, your notes, or tell me to ask you the intake questions live."*

If transcript or notes provided → move to Step 2 (parse).
If "ask me live" → move to Step 3 (interview).

### Step 2 — Parse provided notes against the intake

Read `parmarai/discovery-intake.md` for the canonical question list. For each question, attempt to fill from the notes. Mark gaps as `[unknown — ask Avi]`.

After parsing, surface a one-screen summary:

```
Filled from notes (n/N questions):
- Business name: ✓
- Industry: ✓
- Pain point: ✓
- Goal: ✓
- Budget signal: ✗ [unknown]
- Timeline: ✗ [unknown]
...

Want me to ask you about the gaps, or move forward with what's here?
```

### Step 3 — Ask only the gaps (or all, if no notes)

For each unfilled question, ask conversationally. Use the framings in `parmarai/discovery-intake.md` — don't invent new ones.

**Hard stop questions.** If the prospect can't answer any of these, flag the engagement as a "not-ready" lead and exit cheerfully:

- **What is your goal for this engagement?** No goal → no proposal possible.
- **Budget range?** Range, not exact number. "I don't know" → not ready, recommend a paid scoping conversation first or send the service menu.
- **Timeline / urgency?** "Whenever" → not ready, no scope-able engagement.

If two of three hard-stops fail, exit:

> *"This sounds early-stage. I'd send them the service menu (`parmarai/service-menu.md`) and revisit in 2-3 weeks. Logging this to `decisions/log.md` so we remember."*

Log to `decisions/log.md` with date, prospect name, and "early-stage, deferred."

### Step 4 — Generate the client brief

Write `parmarai/clients/{slug}-brief.md` (create `parmarai/clients/` if it doesn't exist). Use the slug format `{first-name-last-name-OR-business-name-lowercase-kebab}`.

The brief contains:

```markdown
# {Business name} — Discovery Brief

**Date:** {today}
**Contact:** {name, role, email}
**Source:** {how they found ParmarAI}
**Status:** Discovery complete, scope pending

## Business snapshot
{2-3 sentences: industry, size, what they do}

## Stated pain
{1-2 sentences in their own words if possible}

## Goal for this engagement
{specific outcome they want — visitors → leads, leads → bookings, etc.}

## Current stack (what they already use)
- Website: {platform / URL}
- CRM / lead capture: {tool or "none"}
- Booking: {tool or "none"}
- Marketing: {channels / "none structured"}

## Budget signal
{range, or quoted statement}

## Timeline
{when they want to start, when they want to launch}

## Red flags
{any concerning signals — bad-fit indicators, scope creep risk, etc.}

## Next step
{specific — usually "send scope summary, await reaction"}
```

### Step 5 — Draft the scope summary

A scope summary is NOT a proposal. It's a one-page reaction document the prospect can confirm or correct. Cheap to produce, low commitment for the prospect.

Write `parmarai/clients/{slug}-scope-summary.md`:

```markdown
# Scope Summary — {Business Name}

Hi {first name},

Thanks for the call. Here's what I heard, in plain language. Read it,
tell me where I'm wrong, and we'll move to a proposal next.

## What you're trying to do
{1-2 sentence goal restatement}

## What I'd recommend
A {package name from service-menu.md} engagement:
- {Deliverable 1}
- {Deliverable 2}
- {Deliverable 3}

## What's NOT in scope (so we both stay clear)
- {Thing they mentioned but isn't core}
- {Thing that's often confused for scope but isn't}

## Rough timeline
- Week 1-2: {phase}
- Week 3-4: {phase}
- Launch: {target date}

## Investment range
{range matching the package}

## What I need from you to move forward
1. Confirm this matches what you wanted (or correct me).
2. {Asset they need to provide — brand assets, copy, etc.}
3. {Decision they need to make — domain, hosting, etc.}

Reply by {date + 5 business days} and I'll send the full proposal with a kickoff date.

— Avi
```

### Step 6 — Draft the send-email

Short. Pastable into Gmail. Avi reviews and sends.

```
Subject: Scope summary for {business name} — quick read

Hey {first name},

Quick scope summary attached based on our call. Take 5 min to read it
and let me know if I got it right. Once you confirm, I'll send the
full proposal within 48 hrs.

Quickest path to a yes: read it, hit reply with "looks right" or
"change X, Y." That's all.

— Avi
ParmarAI
{parmarai.com}
```

### Step 7 — Log + close

Append to `decisions/log.md`:

```
## {YYYY-MM-DD} — Discovery: {Business name}
- Outcome: {Scope summary sent / Deferred — early-stage / Disqualified — bad fit}
- Brief: parmarai/clients/{slug}-brief.md
- Scope summary: parmarai/clients/{slug}-scope-summary.md
- Next: {action} by {date}
```

Print a 3-line close to chat:

```
✓ Brief: parmarai/clients/{slug}-brief.md
✓ Scope summary draft: parmarai/clients/{slug}-scope-summary.md
✓ Email draft above — review, paste into Gmail, send.

Next: when {first name} replies with "looks right" → run /proposal {slug}.
```

## Critical implementation rules

1. **Never send anything external.** Drafts only. Avi reviews and sends.
2. **Hard-stop questions are non-negotiable.** No goal + no budget + no timeline = not a real engagement. Exit cheerfully.
3. **One run = one brief + one scope summary + one email draft.** No multi-prospect batching.
4. **Use the canonical intake.** Don't invent new questions. If a new question is needed often, add it to `parmarai/discovery-intake.md` permanently.
5. **Files go in `parmarai/clients/`.** Create the folder if missing. One brief per prospect.
6. **Log every run to `decisions/log.md`.** Even deferrals — especially deferrals.
7. **No proposals here.** Proposals are `/proposal`'s job. New-client stops at scope summary.

## Verification (for the implementer)

- **Note-parse test:** paste a real call transcript. Expected: intake fills as much as possible, gaps surfaced explicitly, no fabricated answers.
- **Hard-stop test:** simulate a prospect with no budget and no timeline. Expected: skill exits, suggests sending service menu, logs to decisions/log.md.
- **Scope-summary tone test:** generated scope summary reads in Avi's voice (short sentences, no em dashes, direct), uses a service-menu package (not invented), and explicitly lists what's NOT in scope.
