# n8n AI Personal Assistant

> A suite of 3 interconnected n8n workflows that handle daily briefings, weekly planning, and intelligent email delegation learning — forming a complete AI-powered personal productivity system.

## Workflows Included

| File | Description |
|---|---|
| `Daily Morning Summary.json` | Multi-calendar aggregation + email triage + AI-written daily briefing with Asana task delegation |
| `Weekly Planning.json` | Sunday evening cron that generates a structured executive weekly plan based on your calendar and Asana projects |
| `AI Delegation Learning Listener.json` | Listens for Asana task reassignments, learns your delegation patterns, and improves routing suggestions over time |

## What This System Does

**Daily (weekday mornings):**
- Pulls all events from your work, personal, and family calendars
- Scans and categorizes unread emails
- Creates Asana tasks for delegated emails
- Delivers a concise, direct briefing

**Weekly (Sunday evenings):**
- Reviews your upcoming calendar and open Asana projects
- Generates a prioritized weekly action plan
- Surfaces what to delegate, defer, or focus on

**Continuously:**
- Monitors Asana for task reassignments
- Builds a routing model for future email delegation suggestions
- Learns which team members handle which categories of work

## Tech Stack

- **n8n** (self-hosted recommended for persistent learning state)
- Google Calendar API (multiple calendars, OAuth2)
- Gmail API (OAuth2)
- Asana API (tasks, projects, users)
- Google Gemini API (AI briefing and planning generation)

## Setup

1. **Import all 3 workflows** into n8n
2. **Configure credentials** in n8n:
   - Work Calendar, Personal Calendar (Google Calendar OAuth2)
   - Work Gmail (Gmail OAuth2)
   - Gemini API
   - Asana (Personal Access Token or OAuth2)
3. **Update placeholder values** in each workflow:
   - `YOUR_WORK_EMAIL@yourdomain.com`
   - `YOUR_PERSONAL_EMAIL@gmail.com`
   - `YOUR_FAMILY_CALENDAR_ID@group.calendar.google.com`
   - `YOUR_TIMEZONE` (e.g. `America/Chicago`)
   - `YOUR_ASANA_WORKSPACE_GID`, `YOUR_ASANA_PROJECT_GID_1`, `YOUR_ASANA_PROJECT_GID_2`
   - `YOUR_ASANA_ASSIGNEE_GID` (your own Asana user GID)
   - `https://YOUR_N8N_INSTANCE_URL` (for workflow-to-workflow calls)
4. **Activate** the Delegation Learning Listener first, then the Daily and Weekly workflows

## Architecture

```
Daily Morning Summary ──────────────────────┐
                                             ├──→ Asana (tasks created/updated)
Weekly Planning ────────────────────────────┘         │
                                                       ↓
                           AI Delegation Learning Listener
                           (watches for reassignments → builds routing model)
```

The workflows communicate via n8n webhook calls. The learning listener uses n8n's built-in key-value store to persist routing hints across runs.

## Customization

- Add Slack/Teams delivery at the end of the briefing workflow
- Extend the delegation categories to match your team structure
- Swap Asana for any task manager (ClickUp, Notion, Linear) by updating the Asana nodes
