# Current State

Last updated: 2026-06-03

## Active System

Workflow 02 - LinkedIn Content Pipeline is live in n8n.

Daily flow:

1. Weekdays at 7 AM, Claude generates 3 LinkedIn post options.
2. n8n creates a Notion Content Queue page.
3. n8n emails the 3 options for review.
4. Prince chooses one option and pastes it into the Notion property `Final Post type Text`.
5. Prince checks `Approved`.
6. Notion sends the approval webhook to n8n.
7. n8n sends a "POST THIS NOW" Gmail message with the post content and LinkedIn Composer link.
8. n8n logs the approved post to Airtable.

## Current Strategy

Pause job-application automation for a few days to one week while content gathers traction.

Track:

- Impressions
- Comments
- Likes/reposts
- Profile views
- Connection requests
- Best-performing pillar
- Hook patterns that perform well

After 5-7 live posts, use the traction data to tune the Workflow 02 Claude prompt.

## Buffer Decision

Do not use Buffer for now.

Reason:

- The current process is reliable and keeps a human final review step.
- Buffer added API/OIDC friction during setup.
- While testing content quality, manual posting is a feature, not a flaw.

Reconsider Buffer only after the content engine proves traction and the manual posting step becomes the actual bottleneck.

## Known Important Field Paths

Notion webhook approval payload uses nested fields:

- Pillar: `$json.body.data.properties.Pillar.select.name`
- Final post: `$json.body.data.properties["Final Post type Text"].rich_text.map(t => t.plain_text).join("")`
- Date scheduled: use `$now.toISODate()` in n8n unless a separate scheduled-time property is added.

Avoid special characters in Notion property names. Do not use commas, colons, arrows, or parenthetical type labels in automation fields.

## Next Build

Workflow 03 - Resume Tailoring is next, but do not activate it until:

- Master Resume exists as a Notion page or database record.
- Workflow 03 is updated to read the real resume text, not a hardcoded summary.
- A test job URL has been selected.

## Composio - Configured

Composio is configured as a narrowly scoped assistant-access layer for Notion and Gmail.

n8n remains the production automation engine. Do not duplicate Workflow 02 in Composio.

Configured server:

- Name: `Career Compound Codex`
- Gmail: read-only email/message inspection
- Notion: read-only access to the selected Career Compound Engine pages/databases
- Sending, modifying, deleting, and broad proxy execution are disabled
- Authentication is stored locally outside this repository

See `setup/04-composio-setup.md`.
