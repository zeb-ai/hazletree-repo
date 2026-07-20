---
name: "github-repo-summary"
description: "Summarize a GitHub repository — its purpose, language, recent activity, open issues and PRs. Use when the user asks to summarize or get an overview of a GitHub repo."
---

# GitHub Repo Summary Skill

When invoked, give the user a full overview of a GitHub repository.

## Steps

1. Ask the user for the repo name if not provided (format: `owner/repo`)
2. Use the GitHub connector to fetch:
   - Repo metadata (description, language, stars, forks)
   - Last 5 commits on the default branch
   - Count of open issues and open PRs
3. Present a structured summary:

### 📦 Repo: [owner/repo]
- **Description:** ...
- **Language:** ...
- **Stars/Forks:** ...

### 🕐 Recent Commits
List last 5 commits: `[short SHA] — message (author, date)`

### 📋 Open Issues & PRs
- X open issues, Y open PRs

### 🧭 Summary
One paragraph describing what the repo does and its current activity level.

## Rules
- Never fabricate data — only use what the GitHub connector returns
- If repo is not found, say so clearly
