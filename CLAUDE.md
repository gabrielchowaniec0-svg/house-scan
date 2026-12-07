# House Scan

Public website: a user uploads a phone video of their home → a cloud GPU turns it into a
Gaussian splat → they view a photo-real 3D walkthrough in the browser.

**Read `docs/PLAN.md` first.** It has the architecture, the stack, the day-by-day checklist and
a progress log. Work through the checklist in order unless the user says otherwise.

## Stack
- `web/`: Next.js (App Router, TypeScript), Tailwind, three.js + Spark splat renderer. Hosted on Netlify.
- `worker/`: Python pipeline on Modal (ffmpeg → GLOMAP → gsplat → .spz).
- Supabase for auth and Postgres (Row Level Security on every table). Cloudflare R2 for files.

## Rules
- **This repo is public. Never commit secrets.** Keys go in `.env.local` (gitignored) or the
  hosting dashboards. Commit an `.env.example` with placeholder values only.
- Scans are private by default. Never log or expose another user's files or URLs.
- Large uploads go directly from the browser to R2 via presigned URLs, never through our API.
- Before using a library API you are unsure of, check its current docs; this field moves fast.

## Session routine
- At the end of each session: tick the checklist boxes in `docs/PLAN.md`, add a progress log
  line, then commit and push.
