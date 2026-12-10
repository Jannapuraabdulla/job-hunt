# Job Hunt – Shakeel Abdulla

A personal job-search system that runs every day without Claude.

**Website:** `index.html` (GitHub Pages). **Database + automation:** Supabase project `shakeel-job-hunt` (ref `eckcxkjhaxaghxxpmfhn`, region Mumbai).

## What runs automatically (Dubai time)

| Time | Job | What it does |
|---|---|---|
| 00:30 | `fetch-jobs` (search) | JSearch (Google Jobs) for your keywords + starts Apify LinkedIn/Indeed scrapers |
| 02:00 | `fetch-jobs` (collect) | Pulls Apify results, filters, scores, saves |
| 03:00 | `fetch-jobs` (careers) | Checks 25 company career pages a night for new job links / changes |
| 10:00 | `send-outreach` | Sends up to **20** HR emails from your Outlook with your CV attached |
| 21:00 | `daily-digest` | Reads Outlook for replies/bounces, writes the day's summary to the website and emails it to you |

Rules applied everywhere: salary ≥ AED 12,000 (or not shown), Dubai / Sharjah / RAK / Al Ain / northern emirates only, **no Abu Dhabi**, **never NAFFCO or Quad Dream**.

## One-time setup (Settings page)
1. Sign in with shakeel.abdulla@hotmail.com (first time: "Create password", confirm the email).
2. Upload your general CV (attached to HR emails).
3. Import `Shakeel_Job_Search_Tracker.xlsx` to load all history.
4. Paste the JSearch key (rapidapi.com → JSearch, free plan) and Apify token.
5. Register the Outlook app (steps are on the Settings page) and click **Connect Outlook**.

## Changing things later
- Keywords, locations, salary floor, excluded companies → Settings → Search rules.
- Email template and daily cap → Settings.
- Schedules → Supabase dashboard → Database → Cron jobs.
- Code: `supabase/functions/*` (Deno / TypeScript), deploy with `supabase functions deploy <name> --no-verify-jwt`.

## Tables
`jobs`, `applications`, `contacts`, `outreach`, `companies`, `daily_summaries`, `activity_log`, `settings`, `app_secrets` (your keys – only you can read them), `internal_secrets` (cron key, server-only).
