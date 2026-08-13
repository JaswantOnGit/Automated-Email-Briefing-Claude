# Automated Morning Email Briefing with Claude

A scheduled agentic workflow that connects **Claude Desktop** to **Gmail** and **Notion**, reads the inbox each weekday morning, categorizes messages by urgency and sender priority, logs the important ones to a Notion database, and drafts replies that match the user's own writing style — removing the need to manually triage email before the workday starts.

![Architecture Diagram](architecture/architecture-diagram.png)

---

## Overview

| | |
|---|---|
| **Type** | AI workflow automation / personal productivity agent |
| **Platform** | Claude Desktop (Projects, Skills, Connectors, Scheduled Tasks) |
| **Integrations** | Gmail, Notion |
| **Trigger** | Scheduled (weekdays, 7:30 AM) + on-demand via Claude mobile |
| **Build time** | ~1–2 hours |

This project simulates a real delivery pattern for AI Project Managers: taking a repetitive, judgment-based task (inbox triage) and turning it into a governed, reusable, scheduled workflow — with clear categorization logic, a documented reasoning process, and an auditable output trail.

---

## How it works

1. **Trigger** — A scheduled task fires every weekday at 7:30 AM, or the workflow is dispatched manually from the Claude mobile app.
2. **Read** — The Gmail connector pulls recent inbox messages into the active Claude Project.
3. **Categorize** — A reusable Skill (`Morning Briefing`) applies rules learned from the user's own writing style and prioritization preferences to sort each email into one of three buckets:
   - **Needs Response** — flagged by sender (manager, recruiter, hiring manager) as well as content urgency; a draft reply is generated in the user's voice.
   - **FYI** — relevant updates that don't require action.
   - **Delegatable** — tasks someone else could reasonably own; a likely delegate is suggested when the context makes it obvious.
4. **Log** — Every processed email is written to a Notion database (`Email Briefings`) with subject, sender, category, date received, status, and a one-line summary.
5. **Review** — The user gets a structured morning briefing instead of a raw inbox, and a persistent, reviewable record in Notion.

---

## Key tools and concepts

- **Claude Desktop Connectors** — secure, built-in integrations to Gmail (read) and Notion (write), configured once and reused across sessions.
- **Claude Projects** — persistent instructions so the briefing workflow doesn't need to be re-prompted every morning.
- **Reusable Skills** — a single `Morning Briefing` skill encapsulating categorization rules, priority logic, and writing-style matching.
- **Scheduled Tasks** — native weekday scheduling so the workflow runs without manual effort.
- **Prompt iteration** — the categorization logic was refined after testing (see [RAID Log](docs/raid-log.md)) to weight sender identity alongside message content, preventing important emails from important contacts being mis-classified as low priority.

---

## Governance artifacts

This project was documented using a lightweight AI delivery governance framework, applied here at a scale appropriate for a personal automation build:

| Artifact | Purpose |
|---|---|
| [Project Charter](docs/project-charter.md) | Scope, objectives, and success criteria |
| [RAID Log](docs/raid-log.md) | Risks, assumptions, issues, and dependencies — including the prompt-iteration decision |
| [RACI Matrix](docs/raci-matrix.md) | Roles and responsibilities across build, test, and operate |
| [Quality Gate Scorecard](docs/quality-gate-scorecard.md) | Pass/fail checks before treating the workflow as production-ready |
| [UAT Checklist](docs/uat-checklist.md) | Manual test cases run before scheduling the automation |

---

## Repository structure

```
automated-email-briefing-claude/
├── README.md
├── architecture/
│   └── architecture-diagram.png
├── skill/
│   └── morning-briefing-skill.md
└── docs/
    ├── project-charter.md
    ├── raid-log.md
    ├── raci-matrix.md
    ├── quality-gate-scorecard.md
    └── uat-checklist.md
```

---

## Known limitations

- Categorization accuracy depends on the quality and volume of writing-style examples provided during setup; a thin sample can produce generic-sounding drafts.
- The workflow currently reasons over a fixed lookback window (last 24 hours) rather than tracking read/unread state natively in Gmail.
- Delegate suggestions rely on context clues in the email body and are not validated against an org chart or team roster — they are a suggestion, not an assignment.

These gaps are tracked explicitly in the [Quality Gate Scorecard](docs/quality-gate-scorecard.md) rather than omitted.

---

## Acknowledgments

Built as part of a guided project on [nextwork.ai](https://nextwork.ai).

---

## Author

**Jaswant Singh**, PMP®, AWS Certified AI Practitioner
AI Project Manager · [LinkedIn](https://linkedin.com/in/jaswant-singh-pmp/) · [GitHub](https://github.com/JaswantOnGit)
