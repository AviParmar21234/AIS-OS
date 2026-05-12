# ParmarAI Project Tracker

The single source of truth for active client engagements. Read by `/project-status` to generate weekly status updates.

> *This is a template. The table below is example data — overwrite with real projects as engagements sign. Don't delete completed rows — move them to the **Archive** section at the bottom.*

---

## Active projects

| Slug | Business | Contact | Phase | Started | Target launch | Last week (commitment) | This week (progress) | Blocker on client? |
|---|---|---|---|---|---|---|---|---|
| _no active projects yet_ | — | — | — | — | — | — | — | — |

---

## Phases

Standard ParmarAI engagement phases. Update the **Phase** column as each project advances.

| Phase | What it means | Exit signal |
|---|---|---|
| **Discovery** | Pre-kickoff. Brief written, scope confirmed, proposal in flight. | Proposal signed + deposit paid. |
| **Phase 1 — Alignment** | Week 1. Brand audit, content drafting, wireframes. | Client signs off on wireframes. |
| **Phase 2 — Design** | Week 2-3. Visual design, mobile + desktop comps. | Client signs off on design. |
| **Phase 3 — Build** | Week 3-5. Site implementation, AI add-ons, QA. | Internal QA complete + UAT scheduled. |
| **Phase 4 — Launch** | Week 5-6. UAT, pre-launch checklist, go-live. | Site is live + analytics confirmed. |
| **Post-launch** | 30 days after launch. Support window active. | 30 days elapse or client signs onto retainer. |
| **Closed** | Engagement complete. Final invoice paid. | Move row to archive. |

---

## Weekly tracker workflow

Every Friday before `/project-status` runs:

1. For each active row, update **This week (progress)** with what got done.
2. For each active row, update **Last week (commitment)** with what was promised the previous week — used for accountability.
3. Set **Blocker on client?** to Y if waiting on the client; otherwise N.
4. Update **Phase** if the project advanced.
5. Run `/project-status`. The skill drafts emails based on this state.

After sending Monday morning, copy this week's **This week** into **Last week** of next Friday's update. (Or let `/project-status` do it on next run.)

---

## Capacity rules

- **Ideal concurrent load: 3 active projects.**
- **4 active = warning.** Quality starts slipping. Avi should defer new starts or accelerate launches.
- **5+ active = stop new starts.** Close current engagements before adding more.

`/project-status` reports the count and flags overload in the internal weekly summary.

---

## At-risk indicators

A row is **at-risk** if any of these are true:

- Blocker on client > 7 days unresolved
- Phase hasn't advanced in 2+ weeks (with no documented reason)
- Client has skipped two scheduled check-in calls
- Scope discussion has surfaced that wasn't in the proposal

When a row goes at-risk, log it to `decisions/log.md` with the cause and the planned response.

---

## Archive

Completed projects move here. Keep the row for portfolio reference, retrospective, and `/level-up` pattern-spotting.

| Slug | Business | Phase ended | Launch date | Duration | Notes |
|---|---|---|---|---|---|
| _no completed projects yet_ | — | — | — | — | — |

---

## Editing rules

1. **The tracker is the truth.** If a project state isn't in here, it doesn't exist for the OS.
2. **Update on Friday.** That's the discipline. `/project-status` is designed around this cadence.
3. **Don't delete rows.** Archive them.
4. **Schema changes go in `decisions/log.md`.** If you add a column, document why.
