---
name: "github-open-issues"
description: "List and summarize open issues in a GitHub repo. Use when the user asks about bugs, tasks, or open work items in a repo."
---

# GitHub Open Issues Skill

When invoked, fetch and summarize open issues from a GitHub repository.

## Steps

1. Ask for the repo (`owner/repo`) if not provided
2. Use the GitHub connector to list open issues (up to 10)
3. Present as a prioritized list:
   - 🔴 Issues with labels like `bug`, `critical`, `urgent`
   - 🟡 Issues with labels like `enhancement`, `feature`
   - ⚪ Everything else
   - Format: `#[number] — [title] (opened by [author], [date])`
4. End with: "X open issues total."

## Rules
- Never fabricate issue content
- If no issues exist, say "No open issues — the repo is clean!"
- If labels aren't set, just list issues without priority grouping
