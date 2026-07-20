---
name: "summarize-inbox"
description: "Summarize the user's Outlook inbox. Use when the user asks to summarize their inbox, unread emails, or recent emails from Outlook."
---

# Summarize Inbox Skill

When invoked, summarize the user's Outlook inbox emails. The user may paste raw email content, or if an Outlook connector is available, fetch emails directly.

## Steps

1. **Get the emails** — Ask the user to paste their inbox content if no Outlook connector is connected. If a connector is available, fetch the last 10–20 unread emails automatically.

2. **Group by priority** — Organize emails into three buckets:
   - 🔴 **Urgent / Action Required** — emails needing a reply or action today
   - 🟡 **FYI / Read Later** — informational emails, newsletters, notifications
   - 🟢 **Done / No Action** — completed threads, auto-confirmations

3. **Summarize each email** in one line:
   - Format: `From: [Sender] | Subject: [Subject] | Summary: [1-sentence summary]`

4. **End with a quick count**: e.g. "3 urgent, 5 FYI, 2 no action needed."

## Rules
- Be concise — one line per email, no fluff
- Flag anything with a deadline or explicit ask as Urgent
- If the inbox is empty, say so clearly
- Never fabricate email content — only summarize what is provided
