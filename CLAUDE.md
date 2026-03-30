# Pesty Status App — CLAUDE.md

## Project Overview

A Claude-powered client status dashboard for Pesty. Pulls data from Notion, Asana, Gmail, Slack, and Fathom (via Notion mirror). Uses Claude API (claude-sonnet-4-6) with tool_use to synthesize client health: profile, projects, next steps, sentiment, and risks.

## Stack

- **Backend:** Node.js + Express
- **Auth:** Google OAuth 2.0 (Passport.js) — restricted to Pesty Google Workspace domain
- **Database:** SQLite (better-sqlite3) — user sessions, client registry, analysis cache
- **AI:** Anthropic SDK — claude-sonnet-4-6 with agentic tool_use loop
- **Frontend:** Vanilla HTML/CSS/JS, no build tools

## Running the App

```
npm install
cp .env.example .env   # fill in your keys
node server.js
```

Open http://localhost:3000

## Architecture

```
server.js              Entry point, Express setup, middleware
config/constants.js    Model name, cache TTL, rate limits
db/database.js         SQLite schema + query helpers
middleware/auth.js     Session guard, redirects to / if not logged in
middleware/rateLimiter.js  Per-user throttle on /api/analyze
routes/authRoutes.js   Google OAuth flow
routes/clientRoutes.js GET /api/clients, GET /api/clients/:id
routes/dashboardRoutes.js POST /api/analyze/:clientId
services/
  notionService.js     Query Notion Databases API
  asanaService.js      Query Asana Projects + Tasks API
  gmailService.js      Query Gmail API using user's OAuth token
  slackService.js      Query Slack search.messages API
  fathomService.js     Query Fathom-mirror Notion DB (graceful degradation)
  claudeService.js     Agentic loop: tool_use → execute → synthesize
tools/toolDefinitions.js  All 5 Claude tool schemas
public/
  index.html           Login page
  dashboard.html       Main dashboard (auth-protected)
  css/                 Styles
  js/                  Client-side JS
scripts/
  seedClients.js       One-time script to populate client registry from Notion
```

## Client Registry

Clients are stored in the SQLite `clients` table — NOT auto-discovered at runtime.
Each row maps a human-readable name to external IDs:
- `notion_database_id` — the client's Notion database
- `asana_search_term` — used to match Asana project names
- `slack_channel_name` — Slack channel to search
- `gmail_domain` — client's email domain for Gmail search
- `fathom_notion_db_id` — optional Notion DB where Zapier pushes Fathom call summaries

To add a new client:
1. Add the Notion integration to their database in Notion (Connections → add integration)
2. Run `node scripts/seedClients.js` to list all visible Notion DBs with their IDs
3. Insert a row into the `clients` table with the appropriate IDs

## Fathom Integration

Fathom has no public API. Use Zapier:
- Trigger: Fathom call completed
- Action: Create a page in the Fathom Mirror Notion database with call summary, action items, client name, and date
- The app reads this Notion DB via `fathomService.js`

## Git & GitHub

Commit and push after each meaningful change. Repo: github.com/bud-pesty/pesty-status-app
