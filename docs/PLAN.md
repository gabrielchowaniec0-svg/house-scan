# House Scan — Project Plan

A public website where anyone records a video walking through their home on their phone,
and gets back a **photo-real 3D walkthrough** they can view and share in the browser.

- **Phase 1 (this week):** photo-real walkthrough (Gaussian Splatting from phone video).
- **Phase 2 (later):** accurate measurements & floor plans (LiDAR on iPhone Pro / iPad Pro).
- **Phase 3 (later):** paid plans (Stripe), whole-house merged models.

---

## 1. How it works

```
 Phone video ──► [Web app] ──presigned upload──► [Cloudflare R2: videos]
                     │
                     ├─ creates scan row ──► [Supabase: auth + Postgres]
                     │                              ▲
                     └─ starts job ──► [Modal GPU worker] ──status updates──┘
                                         1. ffmpeg: extract frames, drop blurry ones
                                         2. GLOMAP/COLMAP: solve camera positions
                                         3. gsplat: train the Gaussian splat
                                         4. compress to .spz
                                         5. upload ──► [Cloudflare R2: scans]
                                                              │
 Browser 3D viewer (three.js + Spark) ◄───────────────────────┘
```

## 2. Stack (decided)

| Piece | Choice | Why |
|---|---|---|
| Web app | Next.js (App Router, TypeScript) + Tailwind | Frontend and API routes in one place |
| 3D viewer | three.js + Spark (Gaussian splat renderer) | Splats and regular meshes in one scene |
| Hosting | Netlify | Free tier, easy deploys |
| Auth + DB | Supabase (Postgres with Row Level Security) | Accounts and per-user privacy out of the box |
| File storage | Cloudflare R2 | No egress fees; splats are big and viewed often |
| GPU processing | Modal (serverless GPU, Python) | Scales to zero, pay per second, no idle cost |
| Pipeline | ffmpeg, GLOMAP (COLMAP fallback), gsplat | Open source, current best-practice splat pipeline |
| Payments (later) | Stripe | Phase 3 |

Library choices get a quick re-check when each piece is built (this space moves fast).

## 3. Repo layout

```
house-scan/
  CLAUDE.md            instructions for Claude sessions
  docs/PLAN.md         this file (keep the progress checklist current)
  docs/CAPTURE_GUIDE.md
  web/                 Next.js app (viewer, upload, dashboard, API routes)
  worker/              Python GPU pipeline, deployed to Modal
  supabase/            SQL migrations
```

## 4. The week

### Day 1: Viewer (no accounts or GPU needed)
- [ ] Scaffold `web/` (Next.js + Tailwind + three.js + Spark)
- [ ] Viewer page: load a sample splat; drag in a local `.ply` / `.spz` / `.splat` file
- [ ] Orbit controls and loading progress
- [ ] Test with a room scanned in Scaniverse or Polycam and exported
- [ ] Deploy a preview to Netlify

### Day 2: Processing pipeline (video → splat)
- [ ] `worker/` pipeline runnable from the command line on Modal
- [ ] ffmpeg frame extraction with a sharpness filter (~200–400 frames per room)
- [ ] GLOMAP camera poses → gsplat training → `.spz` compression
- [ ] First real result: one room filmed on the iPhone 17 Pro Max

### Day 3: Quality and the capture guide
- [ ] Tune frame count, training steps and resolution for speed vs. quality
- [ ] Clean up floaters (stray blobs) and set a sensible scene scale and orientation
- [ ] Write `docs/CAPTURE_GUIDE.md` (also shown in the app before upload)
- [ ] Measure cost and time per room on Modal

### Day 4: Accounts, upload and jobs
- [ ] Supabase: auth, plus `profiles`, `scans` and `scan_jobs` tables with RLS
- [ ] Direct-to-R2 resumable upload of large videos (presigned URLs)
- [ ] API route starts the Modal job; the worker reports progress to Supabase
- [ ] Live progress UI: queued → extracting → solving → training → ready

### Day 5: Viewer features and dashboard
- [ ] First-person walk mode (WASD + mouse; touch joystick on mobile)
- [ ] "Dollhouse" overview and smooth camera transitions
- [ ] Room labels and info hotspots
- [ ] "My scans" dashboard; unlisted share links

### Day 6: Linking rooms + public-site hardening
- [ ] A "house" groups several room scans; doorway hotspots jump between rooms
- [ ] Quotas (free scans per month, max video length and size) and rate limits
- [ ] Strip GPS/location metadata from uploads; scans are private by default
- [ ] Privacy policy and terms pages

### Day 7: Polish and launch
- [ ] Landing page with a demo scan
- [ ] Test the full flow on the Galaxy S25 Ultra (Android) and the iPhone
- [ ] Error handling: failed jobs, bad videos, refunding quota on failure
- [ ] Production deploy

## 5. Public-site concerns
- **Privacy:** a 3D scan of someone's home is sensitive. Scans are private by default,
  sharing is opt-in (unlisted link), location metadata is stripped, and deletion
  removes the files from R2.
- **Cost control:** every scan costs GPU time, so free accounts get a quota and
  limits on video length and size. Paid plans come in Phase 3.
- **Abuse:** require login to upload; enforce rate limits and file-type checks.
- **Secrets:** this repo is public. Keys live only in `.env.local` (gitignored) and in
  the hosting dashboards. Never commit them.

## 6. Later phases
- **Phase 2, measurements:** an iOS capture app (RoomPlan / ARKit LiDAR on iPhone Pro)
  that uploads true-scale geometry alongside the video. Splats get real-world scale,
  and we add a measuring tool and an auto floor plan.
- **Phase 3, business:** Stripe subscriptions and pay-per-scan.
- **Phase 4, whole house:** merge rooms into one continuous model.

## 7. Hardware notes
- **Capture phones:** the iPhone 17 Pro Max is the primary dev device (its LiDAR
  is needed for Phase 2). Use the Galaxy S25 Ultra to test Android, since public users
  will have both.
- **GPU:** cloud (Modal) for now. If buying one for local development, it must be
  NVIDIA (CUDA); VRAM matters most. See the README or chat notes for recommendations.

## 8. Progress log
_Add a line here at the end of each work session: date, what got done, what's next._

- 2026-12-07: Plan written, repo created.
