# Environment Variables Reference

Fill these in as you complete setup. Enter them into n8n Settings → Variables.

```
APIFY_API_TOKEN        = YOUR_APIFY_API_TOKEN_HERE  (starts with apify_api_...)
ANTHROPIC_API_KEY      = YOUR_ANTHROPIC_API_KEY_HERE  (starts with sk-ant-api03-...)
AIRTABLE_BASE_ID       = YOUR_AIRTABLE_BASE_ID_HERE  (starts with app...)
AIRTABLE_JOBS_TABLE    = Jobs YOUR_AIRTABLE_PAT_HERE  (starts with pat1...)
AIRTABLE_CONTENT_TABLE = Content YOUR_AIRTABLE_PAT_HERE  (starts with pat1...)
AIRTABLE_OUTREACH_TABLE= Outreach YOUR_AIRTABLE_PAT_HERE  (starts with pat1...)
NOTION_JOBS_DB_ID      = YOUR_NOTION_JOBS_DB_ID_HERE  (32-char UUID from Notion URL)
NOTION_CONTENT_DB_ID   = YOUR_NOTION_CONTENT_DB_ID_HERE
NOTION_REPORTS_DB_ID   = YOUR_NOTION_REPORTS_DB_ID_HERE
NOTION_RESUMES_DB_ID   = YOUR_NOTION_RESUMES_DB_ID_HERE
YOUR_EMAIL             = YOUR_EMAIL_HERE
```

## How to Find Notion Database IDs

1. Open the database in Notion
2. Click Share → Copy link
3. The URL looks like: https://notion.so/yourname/XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX?v=...
4. The 32-character string before the `?` is the Database ID
5. Format it with dashes: XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX

## How to Find Airtable Base ID

1. Open your Airtable base
2. Look at the URL: https://airtable.com/YOUR_AIRTABLE_BASE_ID_HERE/...
3. The part starting with "app" is your Base ID
