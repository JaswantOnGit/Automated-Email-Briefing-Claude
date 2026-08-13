# Project Charter — Automated Morning Email Briefing

## Project name
Automated Morning Email Briefing with Claude

## Sponsor / Owner
Jaswant Singh (self-directed learning project)

## Business problem
Manually reviewing and triaging a personal inbox each morning is repetitive, low-leverage, and prone to inconsistency — urgency is often judged on wording alone rather than sender context, and low-priority messages consume the same attention as high-priority ones.

## Objective
Deploy an agentic workflow that automatically reads, categorizes, logs, and drafts responses to inbox messages on a fixed schedule, reducing manual triage time and improving consistency in how urgent messages are identified.

## Scope

**In scope**
- Gmail connector setup (read access)
- Notion connector setup (read/write access) and a purpose-built `Email Briefings` database
- A reusable Claude Skill encoding categorization rules and the user's writing style
- Weekday scheduled execution (7:30 AM)
- On-demand mobile trigger via Claude dispatch

**Out of scope**
- Sending emails automatically (drafts only — user reviews and sends manually)
- Multi-account or shared inbox support
- Attachment processing or file-based triage
- Integration with calendar or task-management tools beyond Notion

## Success criteria
1. The workflow correctly reads the last 24 hours of inbox activity without manual prompting.
2. Emails are categorized into Needs Response / FYI / Delegatable with sender context factored into the decision, not just message content.
3. All processed emails are logged to Notion with complete metadata (subject, sender, category, date, status, summary).
4. Draft replies for Needs Response items are stylistically consistent with the user's own writing.
5. The workflow runs unattended on the scheduled trigger for five consecutive weekdays without failure.

## Timeline
Single build session, ~1–2 hours, covering connector setup, skill creation, testing, and scheduling.

## Constraints
- Dependent on Claude Desktop's native connector and scheduled task features being available and stable.
- Categorization quality is bounded by the writing-style sample provided during setup.
