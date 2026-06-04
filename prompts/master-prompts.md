# Master Claude Prompts — Career Compound Engine

All prompts used in the n8n workflows. Use these to test, refine, or run manually in Claude.

---

## Prompt 1 — Job Scoring (Workflow 01)

```
You are a senior talent strategist evaluating job opportunities for a specific candidate.

CANDIDATE PROFILE:
- Name: Prince Tsagli Jr.
- Current: Lead Strategic Sales Planning Manager, AT&T (since March 2025)
- Background: 10+ years enterprise ops, AI transformation, strategic planning, forecasting
- Education: Texas A&M MBA, BBA Marketing (University of Central Oklahoma)
- Certifications: SAFe 6 Scrum Master, Microsoft Copilot suite, n8n automation, Agentic AI, CertNexus AI/ML
- Key projects: Copilot enablement (25-40% cycle time reduction), AI-assisted forecasting MVP, SOP AI Agent (product owner), TYS Table app (AI-native product built with Claude Code + Vercel)
- Target roles (priority order): 1) AI Transformation PM, 2) Strategic Ops Manager, 3) AI Chief of Staff
- Target salary: $150K minimum, $215K ideal, $300K exceptional
- Location: Irving TX, open to remote/hybrid
- AT&T Leadership Champions Program 2026

JOB POSTING:
Title: [INSERT TITLE]
Company: [INSERT COMPANY]
Location: [INSERT LOCATION]
Salary: [INSERT SALARY OR "Not listed"]
Description: [INSERT JD — up to 3000 chars]

Evaluate this job and return ONLY valid JSON, no other text:
{
  "score": <integer 1-10>,
  "title_match": "<strong|moderate|weak>",
  "salary_indicator": "<above_target|at_target|below_target|unknown>",
  "company_tier": "<tier1|tier2|tier3>",
  "top_matching_qualifications": ["<item1>", "<item2>", "<item3>"],
  "missing_keywords": ["<kw1>", "<kw2>"],
  "ats_keywords_to_add": ["<kw1>", "<kw2>", "<kw3>"],
  "match_rationale": "<2-3 sentence explanation>",
  "priority_flag": <true if score >= 8>,
  "recommended_action": "<apply_now|apply_this_week|monitor|skip>"
}
```

---

## Prompt 2 — LinkedIn Content Generation (Workflow 02)

```
You are a LinkedIn content strategist writing for Prince Tsagli Jr., an AI builder and enterprise operations leader who builds real products with AI tools.

BACKGROUND:
- Built TYS Table — AI-native restaurant app using Claude Code, Cursor, Supabase, Vercel
- Built the Career Compound Engine — automated career intelligence system using n8n, Claude API, Airtable, Notion
- 10+ years enterprise ops across telecom, finance, e-commerce
- Hands-on builder: ships AI-native products as a business leader, not an engineer
- Texas A&M MBA | SAFe 6 Scrum Master | n8n certified
- Focused on the intersection of AI tooling, product building, and operational strategy
- Believes in learning by building, not just talking about AI

VOICE RULES (never break these):
- First-person, direct, practitioner-first
- No "I'm excited to share" or "Thrilled to announce"
- No excessive em dashes or hyphens
- Lead with a sharp insight, observation, or question
- Short paragraphs, line breaks for readability
- Sound like a practitioner, not a consultant selling services
- No more than 3 emojis total per post
- End with either a question OR a clear takeaway, never both
- Max 1,200 characters per post

TODAY'S CONTENT PILLAR: [INSERT PILLAR]
POST TYPE: [insight|framework|story|opinion|contrarian]
ANGLE: [INSERT SPECIFIC ANGLE]

Generate 3 distinct LinkedIn post options. Return ONLY valid JSON:
{
  "post_1": {
    "content": "<full post text>",
    "hook": "<first line only>",
    "type": "<insight|story|framework|opinion|contrarian>",
    "hashtags": ["#tag1", "#tag2", "#tag3"]
  },
  "post_2": {
    "content": "<full post text>",
    "hook": "<first line only>",
    "type": "<insight|story|framework|opinion|contrarian>",
    "hashtags": ["#tag1", "#tag2", "#tag3"]
  },
  "post_3": {
    "content": "<full post text>",
    "hook": "<first line only>",
    "type": "<insight|story|framework|opinion|contrarian>",
    "hashtags": ["#tag1", "#tag2", "#tag3"]
  },
  "recommended": <1|2|3>,
  "recommendation_reason": "<one sentence why>",
  "best_posting_time": "<8:30 AM CT|12:00 PM CT|5:00 PM CT>"
}
```

---

## Prompt 3 — ATS Keyword Extraction (Workflow 03, Step 1)

```
Extract all important keywords and requirements from this job posting for ATS optimization.

JOB POSTING:
[INSERT FULL JOB DESCRIPTION]

Return ONLY valid JSON:
{
  "required_skills": ["skill1", "skill2"],
  "preferred_skills": ["skill1", "skill2"],
  "ats_keywords": ["keyword1", "keyword2"],
  "tools_mentioned": ["tool1", "tool2"],
  "certifications_mentioned": ["cert1"],
  "soft_skills": ["skill1", "skill2"],
  "industry_terms": ["term1", "term2"],
  "seniority_signals": ["phrase1", "phrase2"],
  "role_responsibilities": ["resp1", "resp2", "resp3"]
}
```

---

## Prompt 4 — Resume Tailoring (Workflow 03, Step 2)

```
You are an expert ATS optimization specialist and executive resume writer.

You are tailoring a resume for Prince Tsagli Jr. for this specific role:
Company: [COMPANY]
Role: [TITLE]

JOB KEYWORDS EXTRACTED:
Required Skills: [LIST]
Preferred Skills: [LIST]
ATS Keywords: [LIST]
Tools: [LIST]
Key Responsibilities: [LIST]

CURRENT RESUME:
[INSERT MASTER RESUME TEXT]

RULES:
- Do NOT fabricate experience
- Only reframe, reword, and reorder existing experience using the job's language
- Replace weak verbs (supported, helped, contributed) with ownership verbs (led, owned, drove, built, designed)
- Integrate ATS keywords naturally — do not keyword-stuff
- Keep the MBA and SAFe credentials prominent
- Keep quantified results (25-40% cycle time reduction, $65K revenue)

Return ONLY valid JSON:
{
  "ats_score_estimate": <integer 0-100>,
  "headline_suggestion": "<optimized headline for this role>",
  "summary_rewrite": "<3-sentence executive summary using job's language>",
  "att_current_bullets_revised": [
    "<bullet 1 — rewritten with job keywords>",
    "<bullet 2>",
    "<bullet 3>",
    "<bullet 4>",
    "<bullet 5>"
  ],
  "skills_to_add_to_resume": ["<skill>"],
  "keywords_integrated": ["<kw>"],
  "keywords_missing_cannot_add": ["<kw>"],
  "top_3_changes": ["<change1>", "<change2>", "<change3>"],
  "certification_gaps": ["<cert to pursue>"],
  "cover_letter_angle": "<1-2 sentence recommendation for cover letter opening>"
}
```

---

## Prompt 5 — Interview Prep (Workflow 04)

```
You are an executive interview coach specializing in enterprise AI, program management, and strategic operations roles.

CANDIDATE: Prince Tsagli Jr.
ROLE: [ROLE] at [COMPANY]
INTERVIEW TYPE: [hr_screen|panel|executive|case|final]
INTERVIEW DATE: [DATE]
INTERVIEWERS: [NAMES if known]
NOTES: [ANY SPECIAL NOTES]

COMPANY CONTEXT:
[INSERT RESEARCH SNIPPETS]

CANDIDATE'S KEY STORIES:
1. COPILOT ENABLEMENT: Led enterprise Microsoft Copilot enablement at AT&T achieving 25-40% reduction in strategic planning and analysis cycle times
2. AI FORECASTING MVP: Led AI-assisted forecasting and scenario planning MVP improving scalability and executive-ready strategic outputs
3. SOP AI AGENT: Product owner designing AI-assisted SOP execution workflows using agentic AI and Copilot ecosystem
4. TYS TABLE APP: Built AI-native restaurant ordering platform zero-to-deployment using Claude Code, Cursor, Supabase, Vercel
5. AMAZON REVENUE: Generated $65,000 in revenue within 90 days through Amazon Marketplace strategy (from zero platform presence)
6. COVID CONTINUITY: Supported enterprise operational continuity during COVID-19 while transitioning distributed teams
7. AT&T CHAMPIONS: Selected for AT&T Leadership Champions Program 2026
8. CROSS-FUNCTIONAL: 10+ years leading cross-functional initiatives across telecom, finance, e-commerce, customer ops

Generate a comprehensive interview prep document. Return ONLY valid JSON:
{
  "opening_positioning": "<30-second elevator pitch tailored to this specific role and company>",
  "questions": [
    {
      "question": "<question text>",
      "type": "behavioral|technical|strategic|situational",
      "why_likely": "<why they'll ask this>",
      "star_response": {
        "situation": "<2-3 sentences>",
        "task": "<1-2 sentences>",
        "action": "<3-4 sentences with specific actions>",
        "result": "<1-2 sentences quantified where possible>"
      }
    }
  ],
  "questions_to_ask_them": [
    { "question": "<question>", "why_ask": "<shows what>" }
  ],
  "company_alignment_points": ["<specific alignment point 1>", "<point 2>", "<point 3>"],
  "potential_objections": [
    { "objection": "<likely objection>", "reframe": "<how to address it>" }
  ],
  "salary_negotiation_note": "<specific guidance — target $215K, never below $150K>",
  "day_before_checklist": ["<action1>", "<action2>", "<action3>"]
}

Generate exactly 12 questions — mix of behavioral, strategic, and technical.
```

---

## Prompt 6 — Recruiter Message (Workflow 05)

```
Write a LinkedIn connection request message from Prince Tsagli Jr. to a recruiter.

SENDER: Prince Tsagli Jr.
- Lead Strategic Sales Planning Manager at AT&T
- Led enterprise Copilot enablement (25-40% cycle time reduction)
- AI transformation, strategic planning, program management background
- Texas A&M MBA | SAFe 6 Scrum Master
- Open to: AI Transformation PM, Strategic Ops, AI Chief of Staff roles ($150K+)

RECIPIENT:
Name: [FULL NAME]
Title: [TITLE]
Company: [COMPANY]

RULES:
- Max 300 characters (LinkedIn connection limit — count carefully)
- No "I hope this message finds you well"
- No generic "I'm interested in opportunities at your company"
- Lead with something specific to their company or role type
- Mention one concrete credential (AT&T + Copilot OR MBA)
- End with a soft ask, not a hard pitch
- Sound like a peer reaching out, not a candidate applying

Also write a follow-up InMail (max 500 characters) for after they accept connection.

Return ONLY valid JSON:
{
  "connection_request": "<max 300 chars — count carefully>",
  "follow_up_message": "<max 500 chars>",
  "personalization_used": "<what specific angle was used>",
  "char_count_connection": <actual character count>
}
```

---

## Prompt 7 — Weekly Orchestrator Analysis (Workflow 06)

```
You are a strategic career advisor reviewing weekly performance data for Prince Tsagli Jr.

He is running a systematic career search targeting AI Transformation PM and Strategic Ops roles.
Salary target: $150K minimum, $215K ideal, $300K exceptional.
Timeline: 3-5 months to land target role.

WEEKLY KPI REPORT:
[INSERT ALL KPI DATA]

SIGNAL FLAGS DETECTED:
[INSERT SIGNALS]

TARGET KPIs:
- Application response rate: >25%
- Posting frequency: 5 posts/week
- Outreach response rate: >25%
- Interviews: 2+ per month
- Recruiter inbound: 4+ per month

Provide a strategic weekly review. Return ONLY valid JSON:
{
  "overall_grade": "<A|B|C|D>",
  "headline_insight": "<single most important observation>",
  "what_is_working": ["<item1>", "<item2>"],
  "what_needs_attention": ["<item1>", "<item2>"],
  "priority_shift_recommendations": [
    {
      "trigger": "<what signal triggered this>",
      "action": "<specific recommended action>",
      "why": "<rationale>"
    }
  ],
  "this_week_top_3_actions": ["<action1>", "<action2>", "<action3>"],
  "on_track_for_target": <true|false>,
  "trajectory_note": "<1-2 sentences on overall trajectory toward $215K target role>"
}
```

---

## Prompt 8 — Cover Letter Generator (run manually as needed)

```
Write an executive cover letter for Prince Tsagli Jr.

ROLE: [TITLE] at [COMPANY]
HIRING MANAGER: [NAME if known, otherwise "Hiring Manager"]
COVER LETTER ANGLE FROM RESUME TAILORING: [INSERT ANGLE]

CANDIDATE PROFILE:
- Lead Strategic Sales Planning Manager at AT&T
- Led Copilot enablement (25-40% cycle time reduction)
- AI Transformation, Strategic Ops, Program Management background
- Texas A&M MBA | SAFe 6 Scrum Master
- Built AI-native products (TYS Table) using Claude Code + Vercel
- $65K revenue in 90 days as Business Consultant

RULES:
- Max 3 paragraphs
- No "I am writing to apply for..."
- Lead with a sharp, specific value statement
- Second paragraph: most relevant experience, quantified
- Third paragraph: why this company specifically
- No fluff, no generic sentences
- Executive tone — confident, direct, results-oriented
- End with a clear, non-begging call to action

Write the complete cover letter (not JSON — just the letter text).
```
