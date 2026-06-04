# Step 1 — Credentials Setup

Complete ALL of these before importing any n8n workflow.

---

## Accounts to Create

### 1. n8n Cloud
- URL: https://n8n.io
- Plan: Starter ($20/month)
- After signup: note your instance URL (e.g. https://yourname.app.n8n.cloud)

### 2. Apify
- URL: https://apify.com
- Plan: Starter ($49/month)
- After signup: go to Settings → Integrations → API token
- Copy your API token → save as APIFY_API_TOKEN

### 3. Anthropic (Claude API)
- URL: https://console.anthropic.com
- After signup: go to API Keys → Create Key
- Copy key → save as ANTHROPIC_API_KEY
- Add $30 credit to start

### 4. Airtable
- URL: https://airtable.com
- Plan: Free
- After signup: go to Account → Developer Hub → Personal access tokens
- Create token with scopes: data.records:read, data.records:write, schema.bases:read
- Copy token → save as AIRTABLE_API_KEY
- Note your Base ID from the URL when viewing your base (starts with "app...")

### 5. Notion
- URL: https://notion.so
- Plan: Free
- After signup: go to Settings → Connections → Develop or manage integrations
- Create new integration: name it "Career Compound Engine"
- Copy Internal Integration Token → save as NOTION_API_KEY
- IMPORTANT: After creating each database, share it with your integration

### 6. Gmail / Google
- You'll use Gmail SMTP or OAuth in n8n
- In n8n: Credentials → New → Gmail OAuth2 → follow flow
- Use the Gmail account that should receive alerts

---

## n8n Credential Setup

In your n8n instance, create these credentials as needed before activating workflows:

### Credential 1: "Apify API"
- Type: HTTP Header Auth
- Name: Apify API
- Header Name: Authorization
- Header Value: Bearer YOUR_APIFY_API_TOKEN

### Credential 2: "Claude API"  
- Type: HTTP Header Auth
- Name: Claude API
- Header Name: x-api-key
- Header Value: YOUR_ANTHROPIC_API_KEY

### Credential 3: "Airtable Token"
- Type: Airtable Personal Access Token
- Name: Airtable Career OS
- Access Token: YOUR_AIRTABLE_API_KEY

### Credential 4: "Notion API"
- Type: Notion API
- Name: Notion Career OS
- Internal Integration Secret: YOUR_NOTION_API_KEY

### Credential 5: "Gmail"
- Type: Gmail OAuth2
- Name: Gmail Career OS
- Follow n8n OAuth flow

---

## n8n Environment Variables

In n8n Cloud: Settings → Variables → Add these:

| Variable Name | Value | Description |
|---------------|-------|-------------|
| APIFY_API_TOKEN | your_token | Apify API token |
| ANTHROPIC_API_KEY | your_key | Claude API key |
| AIRTABLE_BASE_ID | appXXXXXXX | Your Airtable base ID |
| AIRTABLE_JOBS_TABLE | Jobs | Table name |
| AIRTABLE_CONTENT_TABLE | Content | Table name |
| AIRTABLE_OUTREACH_TABLE | Outreach | Table name |
| NOTION_JOBS_DB_ID | notion_db_id | Paste after creating DB |
| NOTION_CONTENT_DB_ID | notion_db_id | Paste after creating DB |
| NOTION_REPORTS_DB_ID | notion_db_id | Paste after creating DB |
| NOTION_RESUMES_DB_ID | notion_db_id | Paste after creating DB |
| YOUR_EMAIL | your_email@example.com | Your email for alerts |

Note: Buffer is intentionally not used in the active Workflow 02 flow. The approval path sends a Gmail "post now" message with a LinkedIn Composer link.

---

## After This Step

Go to `notion/database-schemas.md` and build the Notion workspace.
Then come back and fill in the Notion database IDs above.
