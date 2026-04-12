# CRM Skills by Extruct

Sales operations toolkit for [Claude Cowork](https://claude.com/product/cowork) and [Claude Code](https://code.claude.com). Meeting prep, follow-ups, MEDDPICC scoring, deal intelligence, pipeline review, and account planning — powered by your CRM, email, and meeting data. Each [skill](https://code.claude.com/docs/en/skills) works independently or as part of a daily workflow.

For updates, follow [Danny Chepenko on LinkedIn](https://br.linkedin.com/in/danielchepenko).

## Getting Started

### 1. Install skills

#### Claude Cowork

1. Go to **Customize > Personal Plugins** in [Claude Cowork](https://claude.com/product/cowork)
2. Click **Create Plugin > Add Marketplace**
3. Add the GitHub repo: `extruct-ai/gtm-cowork-skills`

#### Claude Code

Via [skills.sh](https://skills.sh) CLI ([repo](https://github.com/vercel-labs/skills)):

```
npx skills add extruct-ai/gtm-cowork-skills
```

Or via [Claude Code](https://code.claude.com) plugin manager:

```
/plugin marketplace add extruct-ai/gtm-cowork-skills
/plugin install gtm-cowork-skills
```

Skills are stored in `~/.claude/skills/`. Install once, use everywhere across all your projects.

**Updating:** re-run `npx skills add extruct-ai/gtm-cowork-skills` to pull the latest version, or `npx skills update` to update all installed skills at once. For the plugin manager, run `/plugin marketplace update` to refresh and get the latest versions.

### 2. Connect your integrations

These skills pull live data from your sales stack via MCP integrations. Connect the ones you use:

- **Claude Cowork:** go to **Settings > Integrations** and enable each service.
- **Claude Code:** configure MCP servers in your [`.mcp.json`](https://code.claude.com/docs/en/mcp-servers) or connect via [claude.ai integrations](https://claude.ai).

| Integration | What it provides | Used by |
|-------------|-----------------|---------|
| **Attio** | Deals, contacts, companies, tasks, notes | All skills |
| **Gmail** | Email threads, drafts | meeting-prep, meeting-followup, deal-intelligence, deal-reengagement |
| **Google Calendar** | Today's meetings, scheduling | meeting-prep, meeting-followup, meddpicc-post-call |
| **Granola** | Meeting transcripts and notes | meeting-prep, meeting-followup, meddpicc-post-call, deal-intelligence |
| **Anysite** | LinkedIn profiles, company pages | company-people-list, user-context |
| **Extruct** | Company search, enrichment, signal monitoring (AI Tables) | meeting-prep, deal-intelligence, company-people-list, user-context |

### 3. Connect the Extruct MCP

Sign up at [extruct.ai](https://www.extruct.ai) (free plan with 25 monthly credits), then connect the Extruct MCP server. You'll be prompted to sign in with your Extruct account the first time you use a tool.

**Claude Cowork:** go to **Customize → Add custom connector** and set:
- **Name:** `Extruct`
- **Server URL:** `https://api.extruct.ai/mcp`

**Claude Code:** run

```
claude mcp add --transport http extruct https://api.extruct.ai/mcp
```

Skills that don't touch Extruct (meeting-followup, meddpicc-post-call, key-account-plan, deal-reengagement, pipeline-review) work without it.

### 4. Run your first workflow

Describe what you need in Claude:

**Morning prep:**

```
Check my Google Calendar for today's meetings
and give me a prep brief for each external call.
```

**End of day:**

```
Draft follow-up emails for all calls I had today.
Then score them using MEDDPICC and update the deals in Attio.
```

**On demand:**

```
Give me the full picture on the Acme deal —
what's happened, where it stands, and what to watch.
```

## Skills

Use one, combine a few, or run the full daily workflow. No required sequence — each skill works independently.

| Skill | Description | Mode |
|-------|-------------|------|
| **user-context** | Builds a persistent company context file (products, ICP, voice, proof points) that all other skills read from | One-time setup, update on change |
| **meeting-prep** | Pre-call briefing for upcoming meetings. Existing deals: pulls Attio + Gmail + Granola history. Net-new companies: runs deep research on growth signals and talking points | Daily |
| **meeting-followup** | Drafts a follow-up email after a call using Granola transcript, Gmail thread, and Attio deal context. Checks account plan if one exists | Daily |
| **meddpicc-post-call** | Scores today's calls against MEDDPICC, updates Attio deal fields, and creates follow-up tasks. Cumulative — builds on prior scores, never overwrites higher ones | Daily |
| **company-people-list** | Builds an org chart by combining Attio contacts, LinkedIn profiles, Gmail threads, and Granola meeting notes. Classifies each person by influence and relevance, exports CSV | Manual |
| **key-account-plan** | Creates a shareable account plan combining MEDDPICC analysis, people map, deal history, and next steps. Template you can customize with your team structure | Manual |
| **deal-intelligence** | Chat interface for any deal. Pulls Attio, Gmail, Granola, and third-party signals to answer questions about deal status, history, and strategy | Manual |
| **deal-reengagement** | Drafts a re-engagement email for stale deals. Reads all prior context (CRM, email, meetings) and suggests angles to reactivate. Works best with product updates in the context file | Manual |
| **pipeline-review** | Flags deal risks across the active pipeline — stakeholder silence, stalled next steps, competitor threats, MEDDPICC gaps, deal velocity drops. Prioritized risk report with actions | Weekly |

## About Extruct

[Extruct](https://www.extruct.ai): API-first company search and lookalikes engine.

**Core capabilities:**
- **Instant Search**: semantic company search (free, unlimited)
- **Lookalike Search**: find companies similar to your best accounts (free, unlimited)
- **Deep Search**: AI-powered discovery with criteria scoring (1 credit/match)
- **AI Tables**: research any data point per company with AI agents (1 credit/cell)
- **People Finder**: find decision makers with LinkedIn profiles (2 credits/cell)

**Pricing:** Free plan with 25 monthly credits. Starter plan with 500 monthly credits at $49/mo. See [extruct.ai/pricing](https://www.extruct.ai/pricing).

Built by [Danny Chepenko](https://www.linkedin.com/in/danielchepenko/) and [Dima Persiyanov](https://www.linkedin.com/in/persiyanov/)
