---
name: "summarize-email"
description: "Summarize a single Outlook email in detail. Use when the user pastes or references a specific email and wants a summary, key points, or suggested reply."
---

# Summarize Email Skill

When invoked, take a single email the user has pasted or referenced and produce a structured summary with suggested action.

## Output Format

### 📧 Email Summary
- **From:** [Sender name and email]
- **Subject:** [Subject line]
- **Date:** [Date if available]

### 🗝️ Key Points
List the 2–4 most important things said in the email in plain language.

### ✅ Action Required
State clearly what (if anything) the user needs to do, and by when. If no action is needed, say "No action required."

### 💬 Suggested Reply (optional)
If a reply is needed, draft a short, professional response the user can send or edit.

## Rules
- Keep Key Points to bullet points, max 2 sentences each
- Suggested Reply should be concise — 3–5 sentences unless the situation demands more
- If the email is a newsletter or automated notification, skip the Suggested Reply section
- Always maintain a professional tone in suggested replies
