# Notion Command Center — Complete Setup Guide

Build these in order. Each section = one Notion database or page.

---

## Workspace Structure

```
📁 Career Compound Engine (Top-Level Page)
├── 🏠 Command Center Dashboard
├── 📊 KPI Tracker (database)
├── 💼 Jobs Pipeline (database)
├── 📝 Content Queue (database)
├── 📄 Tailored Resumes (database)
├── 📬 Recruiter Outreach (database)
├── 📈 Weekly Reports (database)
├── 📚 Master Resume (page — text)
└── 🧠 Intelligence Notes (page)
```

---

## Step 1 — Create Parent Page

1. In Notion, click **+ New page** in your sidebar
2. Title: `Career Compound Engine`
3. Icon: 🚀
4. Cover: any dark professional image

---

## Step 2 — Jobs Pipeline Database

**Create database inside the parent page.**
Title: `Jobs Pipeline`
View: Board (grouped by Status)

### Properties to Create

| Property Name | Type | Options / Config |
|---|---|---|
| **Job Title** | Title | (default) |
| **Company** | Text | — |
| **Score** | Number | Format: Number |
| **Status** | Select | New · Reviewing · Applied · Phone Screen · Interview · Offer · Rejected · Archived |
| **Priority** | Checkbox | — |
| **URL** | URL | — |
| **Salary Listed** | Text | — |
| **Recommended Action** | Select | apply_now · apply_this_week · monitor · skip |
| **ATS Keywords** | Text | — |
| **Missing Keywords** | Text | — |
| **Match Rationale** | Text | — |
| **Company Tier** | Select | tier1 · tier2 · tier3 |
| **Date Found** | Date | — |
| **Is Remote** | Checkbox | — |
| **Is Tier 1** | Checkbox | — |
| **Interview Type** | Text | (for interview prep tracking) |
| **Interview Date** | Date | — |
| **Follow-Up Date** | Date | (formula: 7 days after Date Found) |
| **Notes** | Text | — |
| **Applied Date** | Date | (set when you change Status to Applied) |

### Formula for Follow-Up Date
```
dateAdd(prop("Date Found"), 7, "days")
```

### Views to Create

**View 1: Board — By Status**
- Group by: Status
- Sort: Score (descending)
- Filter: None

**View 2: Table — High Priority**
- Filter: Priority = checked
- Sort: Score (descending)
- Show: Job Title, Company, Score, Status, URL, ATS Keywords

**View 3: Table — Applied**
- Filter: Status = Applied OR Phone Screen OR Interview OR Offer
- Sort: Applied Date (descending)
- Show: Job Title, Company, Status, Applied Date, Follow-Up Date

**View 4: Table — Today's Queue**
- Filter: Recommended Action = apply_now, Date Found = past 24 hours
- Sort: Score (descending)

---

## Step 3 — Content Queue Database

**Create database inside the parent page.**
Title: `Content Queue`
View: Calendar (by Date Scheduled)

### Properties to Create

| Property Name | Type | Options / Config |
|---|---|---|
| **Post Title** | Title | (use first line of post) |
| **Pillar** | Select | Building with AI · Operational Intelligence · AI Builder Journey · AI Tools & Workflows · Career & AI Strategy |
| **Post 1 Hook** | Text | — |
| **Post 2 Hook** | Text | — |
| **Post 3 Hook** | Text | — |
| **Post 1 Full** | Text | — |
| **Post 2 Full** | Text | — |
| **Post 3 Full** | Text | — |
| **Approved Post Number** | Number | 1, 2, or 3 |
| **Final Post type Text** | Text | (copy or edit the chosen approved post here) |
| **Status** | Select | Pending Review · Approved · Scheduled · Posted · Skipped |
| **Approved** | Checkbox | (checking this triggers the Notion approval webhook) |
| **Date Scheduled** | Date | — |
| **Date Posted** | Date | — |
| **Recommended Post** | Number | — |
| **Best Time** | Text | — |
| **Engagement** | Number | (update after posting — likes + comments) |
| **Platform** | Select | LinkedIn · Newsletter · Both |
| **Type** | Select | Insight · Story · Framework · Opinion · Contrarian |

### Views to Create

**View 1: Calendar**
- Group by: Date Scheduled
- Show: Post Title, Status, Pillar

**View 2: Table — Pending Review**
- Filter: Status = Pending Review
- Sort: Date Created (ascending)

**View 3: Gallery — Posted Archive**
- Filter: Status = Posted
- Sort: Date Posted (descending)
- Show: Post Title, Engagement, Pillar

---

## Step 4 — Tailored Resumes Database

**Create database inside the parent page.**
Title: `Tailored Resumes`
View: Table

### Properties to Create

| Property Name | Type | Options / Config |
|---|---|---|
| **Resume Title** | Title | (auto: Company — Role — Date) |
| **Company** | Text | — |
| **Role** | Text | — |
| **ATS Score** | Number | Format: Number (show as bar) |
| **Status** | Select | Ready for Review · Reviewed · Submitted · Archived |
| **Job URL** | URL | — |
| **Cover Letter Angle** | Text | — |
| **Top Changes** | Text | — |
| **Keywords Integrated** | Text | — |
| **Missing Keywords** | Text | — |
| **Cert Gaps** | Text | — |
| **Date Created** | Created time | — |
| **Submitted** | Checkbox | — |
| **Submission Date** | Date | — |

### Views to Create

**View 1: Table — All Resumes**
- Sort: Date Created (descending)
- Show: Resume Title, ATS Score, Status, Company, Submission Date

**View 2: Table — Ready to Submit**
- Filter: Status = Ready for Review
- Sort: ATS Score (descending)

---

## Step 5 — Recruiter Outreach Database

**Create database inside the parent page.**
Title: `Recruiter Outreach`
View: Table

### Properties to Create

| Property Name | Type | Options / Config |
|---|---|---|
| **Name** | Title | — |
| **Company** | Text | — |
| **Title** | Text | — |
| **LinkedIn URL** | URL | — |
| **Status** | Select | Pending Review · Approved · Connection Sent · Connected · Replied · Meeting Booked · Not Interested |
| **Tier 1** | Checkbox | — |
| **Approved** | Checkbox | — |
| **Message Sent** | Checkbox | — |
| **Connection Message** | Text | — |
| **Follow-Up Message** | Text | — |
| **Char Count** | Number | — |
| **Personalization** | Text | — |
| **Week Of** | Date | — |
| **Date Sent** | Date | — |
| **Follow-Up Date** | Date | (formula: 7 days after Date Sent) |
| **Notes** | Text | — |
| **Response Received** | Checkbox | — |
| **Response Date** | Date | — |

### Formula for Follow-Up Date
```
if(not empty(prop("Date Sent")), dateAdd(prop("Date Sent"), 7, "days"), empty())
```

### Views to Create

**View 1: Table — This Week's Batch**
- Filter: Week Of = this week
- Sort: Tier 1 (checked first), then Name

**View 2: Table — Follow-Up Needed**
- Filter: Message Sent = checked AND Response Received = unchecked AND Follow-Up Date = today or earlier
- Sort: Follow-Up Date (ascending)

**View 3: Table — Connected (Warm Contacts)**
- Filter: Status = Connected OR Replied OR Meeting Booked
- Sort: Response Date (descending)

---

## Step 6 — Weekly Reports Database

**Create database inside the parent page.**
Title: `Weekly Reports`
View: Table

### Properties to Create

| Property Name | Type | Options / Config |
|---|---|---|
| **Report Title** | Title | (auto: Weekly Report — date) |
| **Week Of** | Date | — |
| **Grade** | Select | A · B · C · D |
| **On Track** | Checkbox | — |
| **Applications Sent** | Number | — |
| **Interviews** | Number | — |
| **Response Rate** | Number | Format: Percent |
| **Posts Published** | Number | — |
| **Outreach Sent** | Number | — |
| **Outreach Response Rate** | Number | Format: Percent |
| **Headline Insight** | Text | — |
| **Top Action 1** | Text | — |
| **Top Action 2** | Text | — |
| **Top Action 3** | Text | — |

---

## Step 7 — KPI Tracker Database

**Create database inside the parent page.**
Title: `KPI Tracker`
View: Table

### Properties to Create

| Property Name | Type | Options / Config |
|---|---|---|
| **Week** | Title | (Week of date) |
| **Date** | Date | — |
| **Applications Sent** | Number | — |
| **Response Rate %** | Number | Format: Percent |
| **Interviews Scheduled** | Number | — |
| **Interview Conversion %** | Number | Format: Percent |
| **LinkedIn Profile Views** | Number | (enter manually each week) |
| **LinkedIn Followers** | Number | (enter manually each week) |
| **Follower Growth** | Number | (formula) |
| **Posts Published** | Number | — |
| **Avg Post Engagement** | Number | — |
| **Recruiter Inbound** | Number | (messages received from recruiters) |
| **Outreach Sent** | Number | — |
| **Outreach Response %** | Number | Format: Percent |
| **Salary in Pipeline** | Number | Format: Dollar (track highest offer/discussion) |
| **Notes** | Text | — |

### Formula for Follower Growth
*(requires linked previous week record — do manually for now)*

### Views to Create

**View 1: Table — All Weeks**
- Sort: Date (descending)
- Show all columns

**View 2: Chart — Applications Trend**
*(Use Notion chart if available, or embed a simple Airtable chart)*

---

## Step 8 — Master Resume Page

1. Create a **regular page** (not database) inside parent
2. Title: `Master Resume — Text Version`
3. Add a text block with your FULL resume text
4. This is the source Claude reads for resume tailoring
5. Copy the page ID → set as `NOTION_RESUME_PAGE_ID` in n8n variables

**Important:** Update this page whenever you update your resume.

---

## Step 9 — Command Center Dashboard

**Create a regular page** at the top of the workspace.
Title: `🏠 Command Center`

This is your daily opening page. Build it with linked database views:

### Section 1: Today's Priority Actions
```
Linked view: Jobs Pipeline → Today's Queue filter
Linked view: Content Queue → Pending Review filter
```

### Section 2: High Priority Jobs (This Week)
```
Linked view: Jobs Pipeline → High Priority filter
Columns: Job Title, Company, Score, Status, URL
```

### Section 3: Applications In Progress
```
Linked view: Jobs Pipeline → Applied filter
Columns: Job Title, Company, Status, Applied Date, Follow-Up Date
```

### Section 4: Content Pipeline
```
Linked view: Content Queue → Pending Review filter
Linked view: Content Queue → Scheduled (next 7 days)
```

### Section 5: Outreach Follow-Ups
```
Linked view: Recruiter Outreach → Follow-Up Needed filter
```

### Section 6: Latest Weekly Report
```
Linked view: Weekly Reports → most recent 1 record
```

---

## Step 10 — Integration with n8n

After creating all databases:

1. Share each database with your Notion integration:
   - Open database → Share → Invite → search "Career Compound Engine" → Invite

2. Copy each database ID from its URL:
   - Open database in full page view
   - URL format: `https://notion.so/workspace/XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX?v=...`
   - Copy the ID portion

3. Add to n8n Variables:
   - `NOTION_JOBS_DB_ID` = Jobs Pipeline ID
   - `NOTION_CONTENT_DB_ID` = Content Queue ID
   - `NOTION_RESUMES_DB_ID` = Tailored Resumes ID
   - `NOTION_REPORTS_DB_ID` = Weekly Reports ID
   - `NOTION_RESUME_PAGE_ID` = Master Resume page ID

---

## Automation Tip: Notion Approval Webhook

The active approval flow does not use Buffer.

When you check `Approved` in Content Queue:

1. Notion sends a webhook to n8n: `https://YOUR_N8N_INSTANCE.app.n8n.cloud/webhook/content-approved`
2. n8n sends a Gmail message titled "POST THIS NOW" with the final post content and a LinkedIn Composer link.
3. n8n logs the approved post to Airtable Content.

Webhook content to include:

- `Pillar`
- `Best Time`
- `Final Post type Text`

n8n field paths:

```
Pillar:
$json.body.data.properties.Pillar.select.name

Final post:
$json.body.data.properties["Final Post type Text"].rich_text.map(t => t.plain_text).join("")
```

Notion automations only fire when the checkbox changes to checked. To retest, uncheck `Approved`, save, then check it again.

---

## Daily Workflow in Notion (3 Hours/Day)

```
MORNING (45 min):
  1. Open Command Center
  2. Review today's high-priority job alerts
  3. Approve/edit 1 LinkedIn post from Content Queue
  4. Review recruiter outreach batch if Monday
  
MIDDAY (90 min):
  5. Tailored resume reviews for priority applications
  6. Submit 1-2 applications using tailored resumes
  7. Update application statuses in Jobs Pipeline
  8. LinkedIn engagement (reply to comments on yesterday's post)

EVENING (45 min):  
  9. Update KPI Tracker with any manual metrics (LinkedIn views, followers)
  10. Sunday only: Read weekly report, plan next week
```
