# SkillPilot

A private command centre for AI/ML freelancers. It pulls AI/ML gigs from job boards and freelance
marketplaces, scores each for reliability, ranks them against your own skill profile, and drafts tailored
proposals with Claude. Built for a private group of 25–30 practitioners (live as "AI/ML Freelance Hub").

**Live (invite-only):** https://skillpilot-mauve.vercel.app

## Modules

- **Feed and jobs** — daily multi-source ingestion with precision screening (signal in title and tags,
  not boilerplate).
- **Personal ranker** — match score split into skill overlap, rate alignment and recency; fixed budgets kept
  out of hourly-rate math.
- **Proposals** — three Claude-drafted variants per job, tuned to the platform, capped per member per day.
- **Tracker** — applications and outcomes.
- **Roadmap** — skill gaps mapped to learning resources (79 skills across 10 clusters).
- **Platforms and community** — platform reviews and group intelligence.
- **Weekly digest** email (with opt-out) and an admin audit view.

## Stack

Next.js 16 · React 19 · Supabase (Postgres, Auth) · Drizzle ORM · Anthropic SDK · Resend + React Email ·
Vercel Cron · Vitest.

## Run locally

```bash
npm install
npm run db:migrate
npm run seed:all          # skills, platforms, learning resources
npm run dev
```

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | Supabase Postgres |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` | Supabase |
| `ANTHROPIC_API_KEY` | Proposal drafting |
| `FINDWORK_API_KEY` | Job ingestion source |
| `RESEND_API_KEY` | Weekly digest email |
| `CRON_SECRET` | Protects `/api/cron/*` |
| `ADMIN_EMAILS` | Comma-separated admin accounts |
| `NEXT_PUBLIC_SITE_URL` | Links in emails |

## Scheduled jobs (`vercel.json`)

| Route | Schedule (UTC) |
|---|---|
| `/api/cron/ingest` | Daily 05:00 |
| `/api/cron/refresh-matches` | Daily 01:00 |
| `/api/cron/weekly-digest` | Mondays 07:00 |
| `/api/cron/keepalive` | Every 3 days |

## Tests

```bash
npm test
npm run lint
```
