# Career Compound Engine — Prince Tsagli Jr.
## Automated Career Intelligence & Authority System

---

## Directory Structure

```
career-compound-engine/
├── n8n/                        ← Import these into n8n Cloud
│   ├── 01-daily-job-intelligence.json
│   ├── 02-content-pipeline.json
│   ├── 03-resume-tailoring.json
│   ├── 04-interview-prep.json
│   ├── 05-recruiter-outreach.json
│   └── 06-weekly-orchestrator.json
├── notion/
│   └── database-schemas.md     ← Follow to build Notion workspace
├── prompts/
│   └── master-prompts.md       ← All Claude prompts used in workflows
└── setup/
    ├── 01-credentials-setup.md ← Configure before importing workflows
    ├── 02-first-run-checklist.md
    ├── 03-env-variables.md
    └── 04-composio-setup.md    ← Optional read-only Codex access layer
```

---

## Current Operating Mode

Workflow 02 is live and is the only active workflow while the content engine gathers traction.

Active loop:

1. n8n runs Workflow 02 every weekday at 7 AM.
2. Claude generates 3 LinkedIn post options.
3. n8n creates a Notion Content Queue page and sends an approval email.
4. Prince picks one option, pastes it into the Notion `Final Post type Text` property, and checks `Approved`.
5. Notion sends a webhook to n8n.
6. n8n sends a "POST THIS NOW" Gmail message with the final post and a LinkedIn Composer link.
7. n8n logs the approved post to Airtable Content.

Buffer is intentionally not part of the active flow. Buffer's newer API token behavior blocked direct scheduling, and manual LinkedIn posting keeps the final human review step while content traction is still being validated.

Composio is configured separately as a read-only Codex access layer for selected Notion pages and Gmail messages. It does not replace or duplicate the n8n production workflow.

---

## Strategic Pause

Wait a few days to one week before activating job-application workflows. Review these signals first:

- Impressions
- Comments and replies
- Likes and reposts
- Profile views
- Connection requests
- Which content pillar performs best

---

## Monthly Budget

| Tool | Cost |
|------|------|
| n8n Cloud Starter | $20/mo |
| Claude API (Anthropic) | ~$25/mo |
| Notion | $0 |
| Airtable | $0 |
| **Current active total** | **~$45/mo** |

Apify can be added later when Workflow 01 or recruiter/job sourcing is activated.

---

## Deferred Workflows

- Workflow 01 - Daily Job Intelligence: paused until content signal is reviewed.
- Workflow 03 - Resume Tailoring: next likely workflow, but it should be fixed to use the real Notion Master Resume text before activation.
- Workflow 04 - Interview Prep: useful after active interviews begin.
- Workflow 05 - Recruiter Outreach: pause until positioning is clearer from content traction.
- Workflow 06 - Weekly Orchestrator: useful after at least one week of real activity data exists.
