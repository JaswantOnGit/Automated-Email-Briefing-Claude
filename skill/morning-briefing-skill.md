# Skill: Morning Briefing

**Purpose:** Scan Gmail, categorize new emails, log them to Notion, and draft replies in the user's writing style.

## Trigger
Run on the scheduled weekday task (7:30 AM) or when manually dispatched.

## Steps

1. **Read** — Use the Gmail connector to retrieve emails received in the last 24 hours.
2. **Categorize** — Sort each email into exactly one of:
   - `Needs Response` — the email requires the user's direct attention or reply. An email is Needs Response if either:
     - It is from a priority contact (manager, recruiter, hiring manager, direct reports), **regardless of wording**, or
     - The content itself signals urgency or a direct question/request.
   - `FYI` — informational; no action required (alerts, confirmations, newsletters, updates).
   - `Delegatable` — a task that someone other than the user could reasonably complete. Suggest a likely delegate only when the email content makes the right person obvious; otherwise leave it unassigned.
3. **Log** — For every email processed, write a row to the Notion `Email Briefings` database with:
   - Subject
   - Sender
   - Category
   - Date Received
   - Status (`New` by default)
   - Summary (one sentence, plain language)
4. **Draft** — For each `Needs Response` email, generate a draft reply matching the user's established writing style (tone, greeting/sign-off conventions, sentence length). Do not send — draft only.
5. **Report** — Present the briefing back to the user organized under three headers (Needs Response, FYI, Delegatable), followed by a count of how many emails were logged to Notion.

## Priority contact rule
Always categorize mail from the following as `Needs Response`, even if the wording is neutral or low-urgency:
- Direct manager / supervisor
- Recruiters and hiring managers
- Anyone the user has explicitly flagged as a priority contact

This rule exists because urgency signaled by content alone under-weighted the importance of *who* sent the message — see the RAID Log for the incident that prompted this change.

## Writing style reference
Before first use, the skill should be seeded with 5–10 examples of the user's own sent emails to calibrate tone, greeting style, and typical sign-off. Re-calibrate periodically if draft quality drifts.

## Known limitations
- Lookback window is fixed at 24 hours; does not currently reconcile against Gmail's native read/unread state.
- Delegate suggestions are context-based, not validated against a team roster.
- No failure alerting if a scheduled run does not complete.
