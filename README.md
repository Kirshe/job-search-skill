# job-search-skill

A Claude Code skill that automates job searching and application across LinkedIn, Indeed, Glassdoor, and ATS platforms (Greenhouse, Lever, Workday).

## Install

```bash
gh skill install Kirshe/job-search-skill job-search
```

Or with `--scope user` to install globally:

```bash
gh skill install Kirshe/job-search-skill job-search --scope user
```

## Prerequisites

- `./resume.pdf` must exist in your project root
- For browser automation: [`playwright-cli`](https://www.npmjs.com/package/@playwright/cli) installed globally

```bash
npm install -g @playwright/cli@latest
```

## Usage

```
/job-search [--location <city|remote>] [--type remote|hybrid|onsite] [--salary <min>] [--title <role>] [--exclude <keywords>]
```

**Examples:**

```
/job-search --location remote --type remote --salary 180000 --title "Senior Backend Engineer"
/job-search --title "Staff Engineer" --exclude "crypto,gambling"
/job-search
```

## What it does

| Phase | Action |
|-------|--------|
| 1 | **Resume ingestion** — extracts skills, experience, titles, location from `resume.pdf` |
| 2 | **Preference collection** — job titles, location, salary, company size, excluded industries |
| 3 | **Job search** — targeted WebSearch queries on LinkedIn, Indeed, Glassdoor, Greenhouse, Lever |
| 4 | **Score & rank** — 1-10 score per job (skill fit, seniority, location, salary, company match) |
| 5 | **Apply with consent** — browser automation in headed mode; CAPTCHA/login pauses for you |
| 6 | **Track results** — appends to `.job-search/applied.jsonl`; final summary report |

## Safety

- **Hard consent gate before any applications** — you choose which jobs to apply to
- Browser runs **headed** (visible) so you can watch and take over at any time
- **Never** fills SSN, bank info, or agrees to salary without asking you first
- Pauses on CAPTCHA, login walls, and required cover letters

## Data files

| File | Purpose |
|------|---------|
| `.job-search/preferences.json` | Saved search preferences |
| `.job-search/applied.jsonl` | Application history log |
| `.job-search/cli.config.json` | Playwright CLI config (headed mode) |

## License

MIT
