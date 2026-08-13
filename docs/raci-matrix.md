# RACI Matrix — Automated Morning Email Briefing

| Activity | User (Owner) | Claude (Agent) | Anthropic (Platform) |
|---|---|---|---|
| Define categorization rules and priority contacts | **A / R** | C | — |
| Provide writing-style samples | **A / R** | C | — |
| Configure Gmail connector | **A / R** | I | R |
| Configure Notion connector and database schema | **A / R** | I | R |
| Build and refine the Morning Briefing skill | **A** | **R** | — |
| Read inbox and categorize messages (runtime) | I | **R** | — |
| Log entries to Notion (runtime) | I | **R** | — |
| Draft replies in user's voice (runtime) | I | **R** | — |
| Review briefing and send/edit drafts | **A / R** | I | — |
| Schedule and maintain the weekday trigger | **A / R** | I | R |
| Monitor for failed or missed runs | **A / R** | — | — |

**Legend:** R = Responsible, A = Accountable, C = Consulted, I = Informed

**Note:** Monitoring for failed scheduled runs (last row) is currently a manual responsibility with no automated alerting — tracked as an open item in the [RAID Log](raid-log.md) and flagged as a Fail in the [Quality Gate Scorecard](quality-gate-scorecard.md).
