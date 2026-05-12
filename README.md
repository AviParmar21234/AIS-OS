# ParmarAI OS — AI Operating System for an AI Consulting Practice

> **Personal fork by [Avi Parmar](https://github.com/AviParmar21234).** Built on [Nate Herk's AIS-OS starter kit](https://github.com/nateherkai/AIS-OS) (MIT-licensed). Frameworks Three Ms of AI™ and Four Cs of an AIOS™ © 2026 Nate Herk, used here with attribution. Extended and personalized for ParmarAI's client and operations workflow.

ParmarAI OS is the personal operating system I use to run [ParmarAI](https://parmarai.com) — a premium web design practice with AI-powered add-ons for small and mid-sized service businesses. This repo is open so other solo operators running consulting practices can fork, replace the ParmarAI specifics with their own, and run a similar setup.

---

## What ParmarAI does

Premium AI-powered web design for service businesses. Common engagements:

- Conversion-focused site rebuilds
- Lead capture + intake form automation
- AI chatbot for FAQ + booking deflection
- Booking flow with calendar handoff
- Automated follow-up sequence after first contact

Vertical focus: real estate, hospitality, professional services, local services.

---

## What this OS does for ParmarAI

Compresses the four constant context-switches in a one-person consulting practice: **prospecting → discovery → proposal → delivery.** Each surface below maps to one part of the workflow.

| Surface | Role |
|---|---|
| `CLAUDE.md` | Operating manual — how Claude should help me run ParmarAI |
| `context/` | Static facts: about me, about the business, this quarter's priorities |
| `connections.md` | Registry of every tool the OS can reach (CRM, email, calendar, payments) |
| `parmarai/` | Service templates, discovery intake, proposal scaffolds, project tracker |
| `.claude/skills/` | Capabilities — original ParmarAI skills + inherited framework skills |
| `decisions/log.md` | Append-only record of what I decided and why |

---

## Skills

### ParmarAI-original skills (mine)

| Skill | What it does | When to run |
|---|---|---|
| `/new-client` | Walks a discovery conversation, captures intake answers, drafts a scope summary | After every first call with a prospect |
| `/proposal` | Generates a proposal draft from a discovery brief — package, scope, price, timeline | After discovery is complete and scope is agreed |
| `/project-status` | Generates a weekly client status update from project tracker notes | Friday afternoons before sending Monday update |

### Framework skills (inherited from Nate Herk's AIS-OS — attributed)

| Skill | What it does | When to run |
|---|---|---|
| `/onboard` | One-time setup wizard — 7-question interview + Day-1 file scaffold | Day 1 after cloning |
| `/audit` | Four Cs scoreboard — structural gap report on the OS itself | Day 7, then weekly |
| `/level-up` | Three Ms interview — find one automation per week, scope it, ship it | Every Friday |

The framework skills are taken from the AIS-OS starter kit with attribution preserved in their files.

---

## Two frameworks I borrow (both credited to Nate Herk)

> **Three Ms of AI™** and **Four Cs of an AIOS™** are trademarks of Nate Herk. © 2026 Nate Herk. Used in this fork under MIT with attribution. Full framework breakdown in `references/3ms-framework.md`.

### The Three Ms — operator brain (how I think about AI work)

| M | One-liner |
|---|---|
| **Mindset** | Default Shift, Function Breakdown, Curiosity Rule. *To what extent can AI be leveraged here?* |
| **Method** | Find Constraint → EAD (Eliminate, Automate, Delegate) → Map Process → Pick Autonomy Level → Tie to KPI |
| **Machine** | Lego Principle, Validation Chain, Bike Method, Intern Rule, Kill Switch. *Boring is beautiful. Workflows beat agents.* |

### The Four Cs — what the OS is built around

| # | Layer | One-liner |
|---|---|---|
| 1 | **Context** | The OS knows my business |
| 2 | **Connections** | The OS reaches my tools |
| 3 | **Capabilities** | The OS knows how to do the work |
| 4 | **Cadence** | The OS runs without being asked |

---

## Repo layout

```
ParmarAI-OS/
├── README.md
├── CLAUDE.md                        ← Operating manual
├── EXPANSIONS.md                    ← What to add as the practice grows
├── LICENSE                          ← MIT (original AIS-OS license preserved)
├── aios-intake.md                   ← Source-of-truth for /onboard
├── connections.md                   ← Registry of tools the OS reaches
├── context/                         ← About me, the business, priorities
├── parmarai/                        ← Service templates and operations
│   ├── service-menu.md
│   ├── discovery-intake.md
│   ├── proposal-template.md
│   └── project-tracker.md
├── references/
│   └── 3ms-framework.md             ← Operator brain (Nate Herk, attributed)
├── decisions/
│   └── log.md                       ← What was decided and why
├── archives/                        ← Old stuff — don't delete, move here
└── .claude/skills/
    ├── new-client/SKILL.md          ← ParmarAI-original
    ├── proposal/SKILL.md            ← ParmarAI-original
    ├── project-status/SKILL.md      ← ParmarAI-original
    ├── onboard/SKILL.md             ← Inherited, attributed
    ├── audit/SKILL.md               ← Inherited, attributed
    └── level-up/SKILL.md            ← Inherited, attributed
```

---

## Quick start (if you fork this for your own consulting practice)

1. **Fork the repo** and rename it for your business.
2. **Clone locally** and open in Claude Code.
3. **Run `/onboard`** — 7 questions, ~15 minutes. Drops your Day-1 file set.
4. **Replace `parmarai/`** contents with your own service menu, intake, and templates. The structure stays — content swaps.
5. **Use it for a week.** Bring real client questions. Log decisions via `decisions/log.md`.
6. **Day 7:** run `/audit`. Read the Four Cs gap report. Close one gap.
7. **Day 14:** run `/level-up`. The Three Ms interview surfaces one automation worth building. Build it.
8. **Week 3+:** every Friday, `/level-up`. One shipped artifact per week.

---

## License + attribution

MIT License. Original framework © 2026 Nate Herk. Personal extensions (`parmarai/*`, `/new-client`, `/proposal`, `/project-status`) © 2026 Avi Parmar — also MIT-licensed.

The Three Ms of AI™ and The Four Cs of an AIOS™ are trademarks of Nate Herk. Both frameworks ship in this repo with attribution. Use freely; don't repackage as your own.

If you fork this repo, keep the framework attribution lines intact — they're required by both the MIT license and the trademark notices.
