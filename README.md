# Outlook Summarizer Plugin for Claude Cowork

A Claude Cowork plugin with two skills for summarizing Microsoft Outlook emails.

## Skills

### `/summarize-inbox`
Summarizes your entire Outlook inbox, grouping emails by priority:
- 🔴 Urgent / Action Required
- 🟡 FYI / Read Later
- 🟢 Done / No Action Needed

### `/summarize-email`
Deep-dives a single email with key points, required actions, and a suggested reply.

## Installation

1. In Claude Cowork, go to **Customize → Plugins → +**
2. Choose **Add from a repository**
3. Paste this repository's GitHub URL
4. Click **Sync**

The skills will appear in your `/` slash menu immediately.

## Usage with Outlook Connector

If you have an Outlook connector configured, `/summarize-inbox` will fetch your emails automatically. Without a connector, simply paste your email content and invoke the skill.
