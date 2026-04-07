# CRM Skills — Launch Guide

Quick-start prompts and run modes for each skill. All logic lives in the SKILL.md files — these prompts just kick them off.

---

## 1. user-context
**What:** Builds a persistent company context file (products, ICP, voice, proof points) that all other skills read from.
**Mode:** One-time setup, then update when something changes (new win, new product, new competitor).

**Prompt:**
> Build my seller context from my LinkedIn and our company website. Save it so all other skills can reference it.

---

## 2. meeting-prep
**What:** Pre-call briefing for upcoming meetings. For existing deals: pulls Attio + Gmail + Granola history. For net-new companies: runs deep research on growth signals and talking points.
**Mode:** Daily, first thing in the morning.

**Prompt:**
> Check my Google Calendar for today's meetings and give me a prep brief for each external call.

---

## 3. meeting-followup
**What:** Drafts a follow-up email after a call using Granola transcript, Gmail thread, and Attio deal context. Checks account plan if one exists.
**Mode:** Daily, end of day.

**Prompt:**
> Draft follow-up emails for all calls I had today. Check if there's an account plan before writing.

---

## 4. meddpicc-post-call
**What:** Scores today's calls against MEDDPICC, updates Attio deal fields, and creates follow-up tasks. Cumulative — builds on prior scores, never overwrites higher ones.
**Mode:** Daily, end of day.

**Prompt:**
> Score my calls from today using MEDDPICC and update the deals in Attio.

---

## 5. company-people-list
**What:** Builds an org chart for a target account by combining Attio contacts, LinkedIn profiles, Gmail threads, and Granola meeting notes. Classifies each person by influence and relevance, exports CSV.
**Mode:** Manual, per account.

**Prompt:**
> Build a people map for [company name]. Find who matters and who we're missing.

---

## 6. key-account-plan
**What:** Creates a shareable account plan combining MEDDPICC analysis, people map, deal history, and next steps. Template you can customize with your team structure (CSM, manager, etc.).
**Mode:** Manual, per key account.

**Prompt:**
> Create an account plan for [company name]. Pull in the MEDDPICC data, people map, and deal history.

---

## 7. deal-intelligence
**What:** Chat interface for any deal. Pulls Attio, Gmail, Granola, and third-party signals to answer questions about deal status, history, and strategy.
**Mode:** Manual, on demand.

**Prompt:**
> Give me the full picture on the [company name] deal — what's happened, where it stands, and what to watch.

---

## 8. deal-reengagement
**What:** Drafts a re-engagement email for stale deals. Reads all prior context (CRM, email, meetings) and suggests angles to reactivate. Works best with product updates in the context file.
**Mode:** Manual, when a deal goes cold.

**Prompt:**
> Re-engage [company name]. Draft an email that gives them a reason to restart the conversation.

---

## 9. pipeline-review
**What:** Flags deal risks across the active pipeline — stakeholder silence, stalled next steps, competitor threats, MEDDPICC gaps, deal velocity drops. Prioritized risk report with actions.
**Mode:** Weekly.

**Prompt:**
> Run a pipeline health check on all deals in POC and In Progress. Flag what needs attention this week.

---

## Recommended Daily Workflow

| Time | Skill | Mode |
|------|-------|------|
| Morning | meeting-prep | Daily |
| End of day | meeting-followup | Daily |
| End of day | meddpicc-post-call | Daily |
| Monday | pipeline-review | Weekly |
| As needed | deal-intelligence, company-people-list, deal-reengagement | Manual |
| On change | user-context | Update when new win/product/competitor |
