# RAID Log — Automated Morning Email Briefing

## Risks

| ID | Risk | Likelihood | Impact | Mitigation | Status |
|---|---|---|---|---|---|
| R1 | Categorization relies on wording alone and misclassifies urgent mail from key contacts as low priority | Medium | High | Added explicit sender-priority rule (manager, recruiters, hiring managers → always Needs Response) | Closed |
| R2 | Draft replies sound generic or off-voice | Medium | Medium | Skill was seeded with real examples from the user's sent mail before first run | Open — monitor over time |
| R3 | Scheduled task fails silently on a given morning | Low | Medium | No automated failure alert currently configured | **Open — Fail** |
| R4 | Delegate suggestions are wrong or inappropriate | Medium | Low | Framed as a suggestion only; user makes the final call | Accepted |

## Assumptions

| ID | Assumption | Validation |
|---|---|---|
| A1 | Gmail and Notion connectors remain authenticated between scheduled runs | Confirmed during multi-day testing |
| A2 | A 24-hour lookback window is sufficient to catch all relevant mail | Assumed; not tested against a multi-day backlog |
| A3 | The user reviews the briefing each morning rather than fully trusting automated categorization | Assumed by design — workflow surfaces information, does not act autonomously |

## Issues

| ID | Issue | Resolution | Status |
|---|---|---|---|
| I1 | Early test runs classified recruiter outreach as FYI because the email lacked urgent language | Added the sender-priority rule described in R1 | Resolved |
| I2 | No native alerting if the scheduled task doesn't run | Not yet addressed | **Open — Fail** |

## Dependencies

| ID | Dependency | Owner | Notes |
|---|---|---|---|
| D1 | Claude Desktop Connectors (Gmail, Notion) | Anthropic | Workflow cannot function without both connectors authenticated |
| D2 | Claude Desktop Scheduled Tasks feature | Anthropic | Required for unattended weekday execution |
| D3 | Notion `Email Briefings` database schema | User-defined | Changes to database properties would require updating the skill's write instructions |
