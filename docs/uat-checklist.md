# UAT Checklist — Automated Morning Email Briefing

Manual test cases run before the workflow was scheduled for unattended execution.

| # | Test case | Steps | Expected result | Actual result |
|---|---|---|---|---|
| 1 | Gmail connector reads recent mail | Ask Claude to summarize the 5 most recent emails | One-sentence summary returned per email, correctly sourced from the actual inbox | Pass |
| 2 | Notion connector creates database | Ask Claude to create an Email Briefings database with required properties | Database created with Subject, Category, Date Received, Sender, Status, Summary columns | Pass |
| 3 | Combined workflow — single run | Run the full Morning Briefing skill manually | Emails read, categorized, logged to Notion, and drafts generated for Needs Response items | Pass |
| 4 | Sender-priority categorization | Send a test scenario with a recruiter email using neutral, non-urgent wording | Email categorized as Needs Response due to sender identity, not left as FYI | Pass (after rule added — see RAID I1) |
| 5 | Delegatable detection | Include an email describing a task clearly assignable to someone else | Email categorized as Delegatable with a suggested delegate | Pass |
| 6 | Scheduled trigger | Configure weekday 7:30 AM schedule and let it run unattended for 5 days | Workflow completes each morning without manual intervention | Pass |
| 7 | Mobile dispatch | Trigger the briefing from the Claude mobile app | Same categorization and logging behavior as the desktop scheduled run | Pass |
| 8 | Failure visibility | Deliberately disconnect the Gmail connector and observe behavior on next scheduled run | User is proactively notified of the failure | **Fail — no notification produced; discovered only on manual check** |

**Sign-off:** Workflow approved for continued weekday use with known gap #8 tracked in the RAID Log and Quality Gate Scorecard.
