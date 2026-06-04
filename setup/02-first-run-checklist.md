# First Run Checklist — Validate Each Workflow

Complete in order. Don't activate a workflow until it passes its test.

---

## Pre-Flight (Complete Before Any Workflow)

- [ ] Required credentials created in n8n (Claude, Airtable, Notion, Gmail for Workflow 02; Apify only when job/recruiter workflows are activated)
- [ ] All n8n Variables set (check setup/03-env-variables.md)
- [ ] Notion workspace built (all 7 databases + dashboard page)
- [ ] All Notion databases shared with your integration
- [ ] All Notion database IDs copied into n8n Variables
- [ ] Master Resume page created in Notion with full resume text
- [ ] Airtable base created with 3 tables: Jobs, Content, Outreach

---

## Workflow 01 — Daily Job Intelligence

**Test run (manual):**
1. Import `01-daily-job-intelligence.json` into n8n
2. Re-link all credentials when prompted
3. Click **Execute Workflow** (manual test)
4. Watch for errors in each node

**Validate:**
- [ ] Apify node runs and returns job listings (should see 20-50 items)
- [ ] Filter node removes junk (no internships, no low-level titles)
- [ ] Claude scores at least 1 job (check the response JSON)
- [ ] Airtable shows new records in Jobs table
- [ ] Notion shows new pages in Jobs Pipeline (for score >=8)
- [ ] Gmail: you receive the daily digest email

**Common issues:**
- Apify timeout → increase `waitForFinish` to 180
- Claude parse error → check that response is valid JSON, adjust prompt
- Airtable field names → must match exactly (case-sensitive)

**Activate when tests pass:** Toggle ON in n8n

---

## Workflow 02 — Content Pipeline

**Test run (manual):**
1. Import and re-link credentials
2. Execute manually
3. Check that 3 post options are generated

**Validate:**
- [ ] Claude generates 3 distinct posts with different hooks
- [ ] Notion Content Queue page created with all 3 options
- [ ] Gmail: you receive the approval email with formatted posts
- [ ] Webhook URL copied for Notion approval trigger

**Webhook setup:**
1. Note the webhook URL from the "Post Approved Webhook" node
2. Format: `https://yourinstance.app.n8n.cloud/webhook/content-approved`
3. In Notion, create an automation: `Approved` checked -> send webhook
4. Include these properties in the webhook content: `Pillar`, `Best Time`, and `Final Post type Text`
5. n8n field mapping must use the nested Notion payload:
   - Pillar: `$json.body.data.properties.Pillar.select.name`
   - Final post: `$json.body.data.properties["Final Post type Text"].rich_text.map(t => t.plain_text).join("")`

**Activate when tests pass**

Note: Buffer is not used in the active flow. Approval sends a Gmail "POST THIS NOW" message and logs to Airtable.

---

## Workflow 03 — Resume Tailoring

**Test run (manual with webhook):**
1. Import and re-link credentials
2. Note the webhook URL: `https://yourinstance.app.n8n.cloud/webhook/tailor-resume`
3. Send test POST:
```json
{
  "job_url": "https://jobs.microsoft.com/en-us/job/...",
  "company": "Microsoft",
  "title": "AI Transformation Program Manager"
}
```

**Validate:**
- [ ] Job description fetched from URL
- [ ] Claude extracts keywords (see Parse Keywords node output)
- [ ] Master resume fetched from Notion
- [ ] Claude generates tailored bullets and ATS score
- [ ] Notion Tailored Resumes database shows new page
- [ ] Gmail: you receive resume alert with ATS score

**Note:** NOTION_RESUME_PAGE_ID must be set for the "Get Master Resume" node

**Activate when tests pass** (webhook-based, no schedule needed)

---

## Workflow 04 — Interview Prep

**Test run:**
1. Import and re-link credentials
2. Add `BRAVE_API_KEY` to n8n Variables (get free key at brave.com/search/api)
3. Send test POST to webhook:
```json
{
  "company": "Salesforce",
  "role": "Strategic Operations Director",
  "interview_type": "hr_screen",
  "interview_date": "2026-06-20",
  "interviewer_names": "Test Recruiter",
  "notes": "Initial HR screen, 30 min"
}
```

**Validate:**
- [ ] Company research returns recent news snippets
- [ ] Claude generates 12 questions with full STAR responses
- [ ] Notion page created with full interview prep content
- [ ] Gmail: you receive prep summary email

**Brave API note:** If you don't have Brave API, the Research node will error but the workflow will continue with "Research unavailable" fallback text. That's acceptable.

**Activate when tests pass** (webhook-based)

---

## Workflow 05 — Recruiter Outreach

**Test run (manual):**
1. Import and re-link credentials
2. Execute manually

**Validate:**
- [ ] Apify runs LinkedIn people scraper (may need different actor ID — test first)
- [ ] Filter returns 10 or fewer recruiter profiles
- [ ] Claude generates connection messages under 300 characters
- [ ] Notion Outreach Queue shows new records
- [ ] Airtable Outreach table shows new records
- [ ] Gmail: you receive the weekly batch email

**Important note on Apify actor:**
The `curious_coder~linkedin-people-profile-scraper` actor requires LinkedIn cookies.
Alternative: Use `apify~linkedin-profile-scraper` or manually populate the outreach list.
If Apify LinkedIn scraping is blocked, skip this workflow and manually add recruiter contacts to Notion directly.

**Activate when tests pass**

---

## Workflow 06 — Weekly Orchestrator

**Test run (manual, run after 1 full week of data):**
1. Import and re-link credentials
2. Wait until you have at least 1 week of data in Airtable (Jobs, Content, Outreach)
3. Execute manually

**Validate:**
- [ ] All 3 Airtable queries return records
- [ ] KPI calculation node produces correct numbers
- [ ] Claude generates meaningful recommendations
- [ ] Notion Weekly Reports shows new page with full content
- [ ] Gmail: you receive the Sunday review email

**Activate when tests pass** (runs Sunday 8 AM)

---

## System Validation — Full Flow Test

After all 6 workflows pass individual tests:

**Day 1:**
- Run Workflow 01 manually → check jobs in Notion
- Apply to 1 high-score job manually → update Airtable status to "Applied"
- Run Workflow 02 manually → approve 1 post → receive "POST THIS NOW" Gmail message

**Day 2:**
- Run Workflow 03 manually with a real job URL
- Check tailored resume in Notion

**End of Week 1:**
- Run Workflow 06 manually → review your first weekly report

**If all pass: System is operational. Activate all workflows.**
