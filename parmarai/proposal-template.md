# ParmarAI Proposal Template

**Version 1.0** — template. Bump version on any structural change.

Read by `/proposal` to generate per-client proposals. This file is the structure; the per-client file in `parmarai/clients/{slug}-proposal.md` is the filled instance.

---

## Cover

```
ParmarAI Proposal — {Business Name}

Prepared by: Avi Parmar, ParmarAI
Date: {today}
Valid through: {today + 14 business days}
Contact: {client name, role, email}
```

---

## 1. Summary

Three sentences. No more.

1. **What you want.** What the client said they wanted, in their words from the discovery brief.
2. **What ParmarAI will build.** The package + the headline AI capability.
3. **Why this engagement gets you there.** One sentence tying the build to the Q8 goal from discovery.

Example shape:
> *You want to go from 5 qualified leads a month to 15 by Q3 — without managing more tools. ParmarAI will rebuild your site as a conversion-focused, AI-captured pipeline: chatbot, booking flow, follow-up sequence. The build replaces 4 manual handoffs with one automated capture-to-booking flow, so every qualified visitor becomes a booked call without you watching the inbox.*

---

## 2. Scope of work

Grouped by phase. Use the package from `service-menu.md` as the spine.

**Phase 1 — Discovery + content alignment (Week 1)**
- Brand asset audit
- Content audit / drafting plan based on discovery interview
- Wireframe of site map + key page layouts
- Approval gate: client signs off on wireframes before design

**Phase 2 — Design (Week 2-3)**
- Visual design of {N} key pages: {list}
- Mobile + desktop comps
- One revision round on design before build
- Approval gate: client signs off on design before build

**Phase 3 — Build (Week 3-5)**
- Site implementation on {platform}
- {AI add-on 1}
- {AI add-on 2}
- {AI add-on 3}
- Internal QA on mobile + desktop, three browsers

**Phase 4 — Launch (Week 5-6)**
- Pre-launch checklist (analytics, DNS, redirects, SSL)
- Client UAT — final approval before going live
- Launch
- 30-day post-launch support window begins

Adjust phase dates to actual kickoff. Don't ship phases without explicit dates.

---

## 3. What is NOT in scope

Explicit list. The version from the confirmed scope summary, polished:

- {Out-of-scope item 1}
- {Out-of-scope item 2}
- {Out-of-scope item 3}

> *Anything not listed in Section 2 is out of scope and quoted separately if added later.*

---

## 4. Timeline

```
Kickoff:        {kickoff date}
Phase 1 done:   {date}
Phase 2 done:   {date}
Phase 3 done:   {date}
Launch:         {launch date}
Post-launch support window ends: {launch + 30 days}
```

Real dates, not "weeks." Anchor to the kickoff date the prospect proposed in discovery.

---

## 5. Investment

Pulled from `service-menu.md`. If custom scope, itemize:

```
{Package name}                       {price}
{Add-on 1}                           {price}
{Add-on 2}                           {price}
---
Total                                {sum}

Payment terms:
- 50% deposit on signing
- 50% on launch

Standard revisions: 2 rounds per deliverable. Beyond 2 = scope change, quoted separately.
```

---

## 6. What ParmarAI needs from you

Numbered. Each is a blocker if missing.

1. **Brand assets** — logo files, brand guide if one exists, brand colors + fonts.
2. **Domain access** — registrar login or DNS access to point the new site.
3. **Hosting decision** — use ParmarAI's recommended setup or bring your own.
4. **Content review** — sign-off on the first-draft copy from Phase 1.
5. **Approval gates** — wireframe sign-off, design sign-off, UAT sign-off. Each gate gates the next phase.

Late delivery on any of these shifts the launch date — fees don't change.

---

## 7. After launch

- **30 days of post-launch support included.** Bug fixes, small copy edits, analytics walkthroughs. Not new builds.
- **Ongoing maintenance / iteration** is an optional monthly retainer (see `service-menu.md`).
- **Beyond 30 days,** new work is quoted as scope additions.

---

## 8. Terms

Short. The standard boilerplate:

- **Revisions:** 2 rounds per deliverable included. Beyond that = scope change.
- **Late-asset policy:** if the client is late delivering required assets (Section 6), the timeline shifts. Fees do not.
- **Kill switch:** either party can pause with 5 business days written notice. Deposit is prorated and refunded for unspent work.
- **Ownership:** on full payment, all design files, code, and content transfer to the client. ParmarAI keeps a portfolio right (anonymized if requested).
- **Confidentiality:** standard mutual NDA terms — neither party discloses the other's non-public business information.

---

## 9. Acceptance

```
Approved by: ____________________________  Date: __________
                {Client name and role}

ParmarAI:    Avi Parmar                    Date: __________

Kickoff date: ____________________________

Deposit payment: {payment link}
```

---

## How to use this template (for the implementer)

- `/proposal` fills every `{placeholder}` from the brief, scope summary, and service menu.
- Don't invent dates, prices, or scope items. Pull from the canonical sources.
- If a section can't be filled (missing data in brief), flag it for Avi to fill manually — don't fabricate.
- Bump the version at the top whenever the structure changes. Per-client proposals reference the version they were generated against.
