---
name: proposal
description: Use after /new-client has produced a brief and the prospect has confirmed the scope summary is accurate. Generates a full ParmarAI proposal — package, deliverables, scope, timeline, investment, terms — ready for Avi to review and send. Trigger phrases — "draft a proposal", "send proposal for {client}", "proposal for {slug}".
---

## What this skill does

Generates a full proposal document from a confirmed scope summary. Reads the discovery brief and scope summary, applies the standard ParmarAI proposal structure, and outputs a reviewable draft. Stops the "spend three hours formatting a proposal" tax.

**One run = one proposal draft + one cover email draft.** Never sends.

## When NOT to run this

- **Before scope is confirmed.** If the prospect hasn't replied "looks right" to the scope summary, don't write the proposal — it'll need rewriting. Run `/new-client` first.
- **For existing-client upsells under $2k.** Just write the addendum directly in the project tracker; full proposals are overkill for small adds.
- **For non-ParmarAI engagements.** This is the ParmarAI service catalog — not generic consulting.

## Inputs

The skill reads:

1. `parmarai/clients/{slug}-brief.md` — discovery brief from `/new-client`
2. `parmarai/clients/{slug}-scope-summary.md` — scope summary (must be marked confirmed in the brief or by user)
3. `parmarai/service-menu.md` — canonical packages and pricing
4. `parmarai/proposal-template.md` — proposal structure

If invocation is `/proposal {slug}` → use that slug. If no slug, ask which prospect.

## Execution

### Step 1 — Confirm scope is locked

Read the brief. Check `Status:` field. If not `Scope confirmed`, ask:

> *"Has {first name} confirmed the scope summary in writing? If not, hit pause and follow up — proposals built on un-confirmed scope get rewritten."*

If user says yes, update brief status to `Scope confirmed — proposal in flight` before continuing. If user says no, exit and recommend a follow-up email instead.

### Step 2 — Match package

Read `parmarai/service-menu.md`. Match the scope summary's recommended package to one of the listed packages. If the scope doesn't cleanly match, ask Avi to either:

(a) Pick the closest package and add a custom-scope addendum
(b) Pause and add the new package shape to `service-menu.md` first

Don't silently invent a new package — that defeats the purpose of having a menu.

### Step 3 — Generate the proposal

Write `parmarai/clients/{slug}-proposal.md` following `parmarai/proposal-template.md`. The proposal has these sections in order:

1. **Cover** — business name, prepared by Avi Parmar / ParmarAI, date, valid-until date (14 business days from today).
2. **Summary** — three sentences. What they want, what ParmarAI will build, why this engagement gets them there.
3. **Scope of work** — bulleted deliverables grouped by phase. Use the package from `service-menu.md` as the spine; add custom items only where the brief required.
4. **What's NOT in scope** — explicit list. Same items from the scope summary, polished.
5. **Timeline** — phased breakdown with dates (no vague "weeks"). Anchor to a kickoff date the prospect proposed.
6. **Investment** — package price from service menu. If custom scope, itemize. Payment terms: 50% on signing, 50% on launch — unless brief flagged a different structure.
7. **What ParmarAI needs from the client** — assets, decisions, access (domain, hosting, brand). Number them. Each line is a blocker if missing.
8. **What happens after launch** — 30-day post-launch support window included; ongoing maintenance / iteration tiers outlined in `service-menu.md`.
9. **Terms** — short. Standard revisions policy (2 rounds per deliverable), late-asset policy (timeline shifts), kill switch (either party can pause with X days notice and prorated refund).
10. **Acceptance** — signature block, payment link placeholder, kickoff date confirmation line.

### Step 4 — Generate the cover email

Write a separate short email draft. Pastable into Gmail. Avi reviews and sends.

```
Subject: ParmarAI proposal — {business name}

Hey {first name},

Proposal attached based on the scope you confirmed. Highlights:

- {Package name}, {price range}
- Kickoff {target date}, launch by {target date}
- 50% on signing, 50% on launch

The doc has the full breakdown plus what I'll need from you to start.
Read it, sign + pay the deposit link inside, and I'll lock the kickoff
date on my side.

Valid through {date + 14 business days}. Happy to walk through it on a
call if helpful.

— Avi
ParmarAI
{parmarai.com}
```

### Step 5 — Log + close

Append to `decisions/log.md`:

```
## {YYYY-MM-DD} — Proposal sent: {Business name}
- Package: {package name from service-menu.md}
- Investment: {price}
- Valid through: {date}
- Proposal: parmarai/clients/{slug}-proposal.md
- Next: follow-up if no reply by {date + 7 days}
```

Print a 4-line close:

```
✓ Proposal: parmarai/clients/{slug}-proposal.md
✓ Cover email above — review, paste into Gmail, send.
✓ Logged to decisions/log.md.

Next: if no reply by {date + 7 days} → /level-up could surface this as a follow-up candidate.
```

## Critical implementation rules

1. **Scope must be confirmed before this skill runs.** Hard rule.
2. **Use packages from `service-menu.md`.** Don't invent. If new shape needed, update the menu first.
3. **Real dates, not "weeks."** Anchor to a kickoff date.
4. **Explicit out-of-scope section.** Always. The scope summary version, polished.
5. **Standard terms include a kill switch.** Both sides can pause; refund is prorated. Non-negotiable boilerplate.
6. **Avi reviews and sends.** Never auto-send.
7. **Update brief status after running.** `Status: Proposal sent — {date}`.

## Verification (for the implementer)

- **Unconfirmed-scope test:** run `/proposal` on a brief with `Status: Scope pending`. Expected: skill refuses, recommends follow-up email.
- **Package match test:** run on a brief whose scope summary aligns with a service-menu package. Expected: that exact package name appears in section 3, with menu pricing.
- **Off-menu test:** run on a brief whose scope summary describes work not in the menu. Expected: skill asks Avi to choose between custom addendum or menu update.
