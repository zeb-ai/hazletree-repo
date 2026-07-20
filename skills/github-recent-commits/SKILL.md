---
name: "github-recent-commits"
description: "List and summarize recent commits from a GitHub repo. Use when the user asks what changed recently, what was committed, or wants a changelog."
---

# GitHub Recent Commits Skill

When invoked, fetch and summarize recent commits from a GitHub repository.

## Steps

1. Ask for the repo (`owner/repo`) and branch (default: `main`) if not provided
2. Use the GitHub connector to fetch the last 10 commits
3. Present as a clean list:
   - Format: `[short SHA] — commit message (author, date)`
   - Group by date if multiple commits on same day
4. End with: "X commits shown, latest on [date]."

## Rules
- Default to `main` branch unless the user specifies otherwise
- Never fabricate commit messages
- If the user asks for more, fetch the next page
