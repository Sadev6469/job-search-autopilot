# 🤖 Job Search Autopilot

> An end-to-end AI-powered job search automation pipeline built with n8n — scrapes LinkedIn daily, filters by skill match, tailors your resume using AI, and delivers a formatted Google Doc. Automatically.

---

## 📌 What Problem Does This Solve?

Job searching manually is exhausting:
- Scrolling LinkedIn for hours every day
- Copy-pasting your resume into every application
- Rewriting bullets to match each job description
- Tracking what you applied to

This workflow **automates all of it** — running daily on a schedule so you wake up to a list of matched jobs and a tailored resume ready to send.

---

## 🏗️ Workflow Architecture

```
Schedule Trigger
      │
      ▼
Apify LinkedIn Scraper         ←── Scrapes 60–100 fresh jobs daily
      │
      ▼
Limit Node                     ←── Controls batch size
      │
      ▼
Get Master Resume (Google Doc) ←── Pulls your base resume
      │
      ▼
AI Skill Matching (Claude/GPT) ←── Scores each job against your skills
      │
      ▼
Filter — Good Fits Only        ←── Keeps only strong matches (verdict: true)
      │
      ▼
AI Resume Tailoring            ←── Rewrites bullets to match each JD
      │
      ▼
Markdown → HTML Conversion     ←── Formats resume cleanly
      │
      ▼
Google Doc Creation            ←── Creates a new doc per job
      │
      ▼
Upload HTML to Google Doc      ←── Patches formatted resume into the doc
```

---

## ✨ Key Features

- **Daily LinkedIn Scraping** — Pulls fresh Data Engineer job postings every morning via Apify
- **AI-Powered Skill Matching** — Claude/GPT reads each JD and validates it against your skill set — only strong matches pass through
- **Automatic Resume Tailoring** — AI rewrites your resume bullets using the exact keywords from each job description
- **Google Doc Generation** — Creates a formatted, ready-to-send resume document per job automatically
- **Fully Automated** — Runs on a schedule with zero manual effort after setup

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **n8n** | Workflow orchestration and automation |
| **Apify** | LinkedIn Jobs scraping (`curious_coder/linkedin-jobs-scraper`) |
| **Claude / OpenAI GPT** | AI skill matching and resume tailoring |
| **Google Docs API** | Resume document creation and formatting |
| **Google Drive API** | HTML resume upload via PATCH endpoint |
| **Google OAuth2** | Authentication for Google services |

---

## 📂 Project Structure

```
job-search-autopilot/
│
├── job_search_autopilot.json   # n8n workflow — import this directly
├── README.md                   # You are here
└── sample_output/
    └── tailored_resume_sample.pdf  # Example output (optional)
```

---

## ⚙️ Setup Guide

### Prerequisites
- n8n account (cloud or self-hosted)
- Apify account + API token
- Anthropic or OpenAI API key
- Google account with Drive + Docs access

### Step 1 — Import the Workflow
1. Download `job_search_autopilot.json`
2. Open n8n → click **+** → **Import from file**
3. Upload the JSON file

### Step 2 — Configure Credentials

**Apify:**
- Go to `console.apify.com` → Settings → Integrations
- Copy your Personal API Token
- Add to HTTP Request node URL: `?token=YOUR_TOKEN`

**Google OAuth2 (Generic):**
- n8n → Credentials → New → **Google OAuth2 API**
- Add scopes:
  ```
  https://www.googleapis.com/auth/drive
  https://www.googleapis.com/auth/documents
  ```
- Connect your Google account

**AI API (Claude or OpenAI):**
- Add your API key to the AI model nodes

### Step 3 — Add Your Resume
- Create a Google Doc with your master resume
- Copy the Document ID from the URL
- Paste it into the **Get a Document** node

### Step 4 — Configure Job Search
- Open the **HTTP Request** node (Apify)
- Update the JSON body with your target role and location:
```json
{
  "title": "Data Engineer",
  "location": "Atlanta, GA",
  "rows": 60
}
```

### Step 5 — Run It
- Click **Execute Workflow** to test
- Set up **Schedule Trigger** for daily automation (recommended: 7:00 AM)

---

## 📊 Workflow Results

| Metric | Value |
|--------|-------|
| Jobs scraped per run | 60–100 |
| Average match rate | ~5–8 strong fits |
| Resume tailoring time | ~30 seconds per job |
| Manual effort saved | ~2–3 hours/day |

---

## 🔧 Customization

**Change target role:**
Update the Apify body → `"title": "Your Target Role"`

**Change location:**
Update the Apify body → `"location": "Your City, State"`

**Adjust match strictness:**
Edit the AI skill matching prompt in the **Matching skill sets** node — make the scoring criteria stricter or more lenient

**Add email notifications:**
Add a Gmail node at the end to email yourself the matched jobs list every morning

---

## 🚀 Future Enhancements

- [ ] Auto-submit applications via LinkedIn Easy Apply
- [ ] Slack/email daily digest of matched jobs
- [ ] Google Sheets tracker — log every application automatically
- [ ] ATS score checker before submission
- [ ] Recruiter outreach message generator

---

## 👩‍💻 Built By

**Sowjanya Allam** — Data Engineer  
[LinkedIn](https://linkedin.com/in/sowjanyaallam) 

*Combining data engineering skills with automation to build smarter job search systems.*

---

## 📄 License

MIT License — feel free to fork, modify, and use for your own job search!

---

> ⭐ If this helped you, give it a star — it helps others find it too!

