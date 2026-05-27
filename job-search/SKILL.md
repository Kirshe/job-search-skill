---
name: job-search
description: Automated job search and application agent. Searches LinkedIn, Indeed, and Glassdoor for software engineering roles matching your resume, presents ranked matches scored by skill fit, and optionally applies via browser automation with explicit user consent. Use when the user wants to find new jobs, search for job openings, apply to positions, or automate the job application process.
version: "1.0"
allowed-tools: Read WebSearch WebFetch Bash Write
---

# /job-search

Automated job search and application agent. Searches LinkedIn, Indeed, Glassdoor for software engineering roles matching your resume, presents ranked matches, and applies via browser automation on consent.

## Usage

```
/job-search [--location <city|remote>] [--type remote|hybrid|onsite] [--salary <min>] [--title <role>] [--exclude <keywords>]
```

## Prerequisites

- `./resume.pdf` must exist in the project root
- For application automation: `playwright-cli` must be installed (`npm install -g @playwright/cli@latest`)
- Browser runs in **headed mode** so you can watch and take over at any time

---

## Playwright CLI Config

Before opening the browser for any application, ensure `.job-search/cli.config.json` exists. Create it if missing:

```json
{
  "browser": {
    "launchOptions": {
      "headless": false
    }
  },
  "outputDir": ".job-search"
}
```

Open the browser with this config for every application session:

```bash
playwright-cli open --config .job-search/cli.config.json
```

All subsequent `playwright-cli` commands in the session will use the headed browser.

### User Takeover Pattern

Because the browser is visible, the user can intervene at any point:

1. **Agent pauses**: when blocked (CAPTCHA, ambiguous form, sensitive field), stop issuing commands and tell the user: "Please complete this step in the browser window, then tell me to continue."
2. **User takes over**: user fills in the form, solves the CAPTCHA, or logs in manually in the visible browser window.
3. **Agent resumes**: on user instruction, call `playwright-cli snapshot` to get current page state and continue from there.

---

## Phase 1: Resume Ingestion

1. Read `./resume.pdf` using the Read tool (it supports PDFs natively)
2. Extract the following from the resume:
   - Technical skills (languages, frameworks, tools)
   - Years of experience / seniority level
   - Previous job titles
   - Location / willingness to relocate
   - Education
   - Notable achievements or specializations
3. Present the extracted profile summary to the user for confirmation
4. If resume.pdf is missing, stop immediately with: "No resume found. Place your resume at `./resume.pdf` and run again."

---

## Phase 2: Preference Collection

1. Check if `.job-search/preferences.json` exists:
   - If yes, show saved preferences and ask: "Use these preferences or update them?"
   - If no, proceed to collect preferences
2. Parse CLI arguments if provided: `--location`, `--type`, `--salary`, `--title`, `--exclude`
3. For any missing preferences, ask the user:
   - Target job title(s)
   - Location preference (remote/hybrid/onsite, specific cities)
   - Minimum salary (if any)
   - Company size preference (startup/mid/enterprise/any)
   - Industries to exclude
4. Save collected preferences to `.job-search/preferences.json`:

```json
{
  "titles": ["Senior Backend Engineer", "Staff Engineer"],
  "location": "remote",
  "type": "remote",
  "salary_min": 180000,
  "company_size": "any",
  "exclude": ["crypto", "gambling"],
  "last_updated": "2026-04-28"
}
```

---

## Phase 3: Job Search

1. Load `.job-search/applied.jsonl` if it exists — extract all URLs for deduplication
2. Construct 3-6 WebSearch queries combining:
   - Job titles from preferences
   - Location/remote preference
   - Target platforms: LinkedIn, Indeed, Glassdoor
   - Example queries:
     - `"Senior Backend Engineer" remote site:linkedin.com/jobs 2026`
     - `"Staff Engineer" remote jobs site:indeed.com 2026`
     - `"Senior Backend Engineer" remote hiring 2026`
     - `"Staff Software Engineer" <location> site:boards.greenhouse.io OR site:jobs.lever.co 2026`
3. Run all queries using the WebSearch tool
4. Combine results, deduplicate by URL and company+title
5. Remove any jobs already in applied.jsonl
6. If zero results remain:
   - If all were duplicates: report "No new jobs found since last search on <date>"
   - If searches returned nothing: broaden queries (remove site: filters, try alternate titles) and retry once
   - If still nothing: report to user and suggest adjusting preferences

---

## Phase 4: Scoring & Presentation (CONSENT GATE)

Score each job 1-10 based on:
- **Skill match** (0-4 points): How many of the user's skills match the job requirements
- **Seniority fit** (0-2 points): Does the level match their experience
- **Location match** (0-2 points): Does it match their preference
- **Salary match** (0-1 point): Is it within range (if salary is posted)
- **Company/industry** (0-1 point): Not in excluded list, matches size preference

Present the top 10 jobs in a table:

```
| # | Score | Title | Company | Location | Platform | URL |
|---|-------|-------|---------|----------|----------|-----|
| 1 | 9/10  | Senior Backend Eng | Stripe | Remote | LinkedIn | [link] |
| 2 | 8/10  | Staff Engineer | Vercel | Remote | Greenhouse | [link] |
...
```

For each job, show a brief rationale for the score.

### **HARD STOP — CONSENT GATE**

Ask: "Which jobs would you like me to apply to? Enter numbers (e.g., 1,3,5) or 'none' to skip applications."

**Do NOT proceed to Phase 5 without explicit user consent.**

Also offer: "Would you like me to save any others for later? (They'll be marked as 'saved' in your tracker)"

---

## Phase 5: Browser-Automated Application

For each user-approved job:

1. Ensure `.job-search/cli.config.json` exists (see Playwright CLI Config section above). Open the browser:
   ```bash
   playwright-cli open --config .job-search/cli.config.json <job-url>
   ```
2. Look for an "Apply" or "Easy Apply" button and click it
3. Handle platform-specific flows:

### LinkedIn Easy Apply
- Click "Easy Apply"
- Fill contact info from resume
- Upload resume.pdf when prompted
- Answer screening questions using resume context
- Submit

### Greenhouse / Lever / Workday
- Fill in name, email, phone from resume
- Upload resume.pdf to file upload field
- Fill work history if required (use resume data)
- Answer custom questions conservatively

### General Application Forms
- Fill standard fields (name, email, phone, LinkedIn URL)
- Upload resume where possible
- For free-text fields ("Why do you want to work here?"), generate a brief 2-3 sentence answer based on resume skills + job description

### Safety Rules (HARD STOPS)
- **NEVER** fill fields asking for SSN, tax ID, bank info, or payment details — alert user immediately
- **NEVER** agree to salary expectations without user confirmation — ask first
- On CAPTCHA: pause and tell the user "CAPTCHA detected — please solve it in the browser window, then tell me to continue." On user instruction, call `playwright-cli snapshot` and resume.
- On login wall: pause and tell the user "Login required — please log in in the browser window, then tell me to continue." On user instruction, resume from snapshot.
- On multi-step forms with >5 steps: warn user and ask whether to continue
- If a cover letter is required: ask user if they want a generated one or to skip

4. After each application attempt, record the result before moving to the next job

---

## Phase 6: Tracking & Reporting

1. For each job processed, append a JSONL line to `.job-search/applied.jsonl`:

```jsonl
{"title":"Senior Backend Engineer","company":"Stripe","url":"https://linkedin.com/jobs/123","date_applied":"2026-04-28","status":"applied","platform":"linkedin","notes":"Easy Apply - 3 steps","score":9}
```

Status values:
- `applied` — successfully submitted
- `failed` — could not complete (with reason in notes)
- `saved` — user saved for later
- `skipped` — user explicitly skipped

2. Create the `.job-search/` directory if it doesn't exist

3. Present a final summary:

```
## Job Search Summary

✓ Applied: 3
✗ Failed: 1 (CAPTCHA on Workday)
⊞ Saved: 2
⊘ Skipped: 4

Applied jobs:
- Senior Backend Engineer @ Stripe (LinkedIn Easy Apply)
- Staff Engineer @ Vercel (Greenhouse)
- Platform Engineer @ Datadog (Lever)

Failed:
- Senior SWE @ Oracle — CAPTCHA on application page

Next steps:
- Re-run `/job-search` tomorrow for new postings
- Use `playwright-cli` manually to handle failed applications
- Check `.job-search/applied.jsonl` for full history
```

---

## Error Recovery

- If the browser crashes mid-application: record as `failed`, continue to next job
- If WebSearch returns rate-limited results: wait 5 seconds, retry once
- If resume.pdf is corrupted/unreadable: stop with clear error message
- If `.job-search/applied.jsonl` is corrupted: back it up, start fresh, warn user
