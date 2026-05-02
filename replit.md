# CIVIC OS Maharashtra

A full-stack civic intelligence platform for Maharashtra, India. Citizens report civic issues, AI classifies them, and RPA bots auto-submit complaints to government portals.

## Architecture

- **Monorepo**: pnpm workspace
- **Backend**: Express + TypeScript + PostgreSQL (Drizzle ORM)
- **API Spec**: OpenAPI 3.1 with Orval codegen → React Query hooks + Zod schemas
- **Database**: PostgreSQL via `@workspace/db` (lib/db)
- **Shared libs**: `@workspace/api-spec`, `@workspace/api-zod`, `@workspace/api-client-react`

## Artifacts

| Artifact | Kind | Path | Port |
|---|---|---|---|
| `artifacts/api-server` | API | `/api` | 8080 |
| `artifacts/civic-os` | React+Vite web | `/` | dynamic |
| `artifacts/civic-analytics` | Data-viz dashboard | `/civic-analytics/` | dynamic |
| `artifacts/civic-mobile` | Expo React Native | `/civic-mobile/` | dynamic |

## Database Schema

- `complaints` table: id, title, description, imageUrl, latitude, longitude, district, address, category, department, status (enum), aiConfidence, portalReferenceId, upvotes, language (enum), createdAt, updatedAt, resolvedAt
- `rpa_jobs` table: id, complaintId, portal, status (enum), attempts, lastError, confirmationId, durationSeconds, createdAt, updatedAt
- Enums: `complaint_status` (pending, ai_classified, rpa_queued, submitted, resolved, rejected), `complaint_language` (en, hi, mr), `rpa_job_status` (queued, running, success, failed, retrying)

## API Routes

- `GET /api/healthz` — health check
- `GET /api/complaints` — list with filters (status, category, district, limit, offset)
- `POST /api/complaints` — create complaint
- `GET /api/complaints/:id` — get single complaint
- `PATCH /api/complaints/:id` — update status/classification
- `POST /api/complaints/:id/upvote` — upvote
- `GET /api/analytics/summary` — KPI stats
- `GET /api/analytics/trends` — 30-day daily trend data
- `GET /api/analytics/categories` — complaint breakdown by category
- `GET /api/analytics/districts` — district performance stats
- `GET /api/analytics/rpa-performance` — RPA success rates by portal
- `GET /api/rpa/jobs` — list RPA jobs (filter by status)
- `POST /api/rpa/jobs` — queue new RPA job
- `GET /api/rpa/jobs/:id` — get RPA job details

## Web App (civic-os) Pages

1. `/` — Landing page with live stats, EN/HI/MR language toggle
2. `/complaints` — Browse all complaints with filters + upvote
3. `/complaints/:id` — Complaint detail with AI classification and workflow timeline
4. `/submit` — Submit new complaint form
5. `/admin` — Command center dashboard with Recharts visualizations
6. `/admin/rpa` — RPA job management with dispatch dialog

## Mobile App (civic-mobile) Tabs

1. **Feed** — Browse complaints with district/status filters + search
2. **Report** — Submit new complaint with camera + GPS location
3. **RPA Jobs** — Track RPA automation jobs with status
4. **Analytics** — KPI cards, category progress bars, district table

## Color System (Dark Theme)

- Background: `#07070f` / Card: `#0f0f1a`
- Primary accent: `#f59e0b` (saffron/amber)
- Secondary accent: `#3b82f6` (electric blue)
- Success: `#22c55e`, Destructive: `#ef4444`

## Key Implementation Notes

- Orval config: `lib/api-spec/orval.config.ts` — `schemas` key removed from zod output, post-process step in `lib/api-spec/package.json` writes barrel to `lib/api-zod/src/index.ts`
- API server uses `parseFloat()` for all PostgreSQL `numeric`/`decimal` aggregate results before calling `.toFixed()`
- Expo mobile: `setBaseUrl(\`https://${EXPO_PUBLIC_DOMAIN}\`)` called in `app/_layout.tsx` (outside components)
- All generated hooks return data typed as `T` directly (not wrapped in `{ data: T }`)

## Seed Data

- 15 complaints across 10 Maharashtra districts (Mumbai, Pune, Nagpur, Nashik, Thane, Aurangabad, Solapur, Kolhapur, Satara, Sangli)
- 12 RPA jobs across Maharashtra government portals
- Multilingual complaints: English, Hindi, Marathi
