# Workspace

## Overview

PostFlow — a Social Media Automation & Scheduling SaaS platform. Full-stack React + Express web app in a pnpm monorepo.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend**: React + Vite + Tailwind CSS + shadcn/ui + wouter + React Query
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle) for API, Vite for frontend

## Features

- 10+ social platform support (Twitter/X, Instagram, LinkedIn, Facebook, TikTok, YouTube, Pinterest, Threads, Bluesky, Mastodon)
- Post composer with scheduling (DRAFT / SCHEDULED / PUBLISHED status)
- **Landing page** (`/`) — public marketing page; redirects to `/dashboard` if logged in
- **Postiz-style Composer** (`/composer`) — multi-account selector, per-platform char counters, live previews (Twitter/Instagram/LinkedIn/Facebook), AI generation, schedule picker
- **All-platform OAuth** — LinkedIn, Twitter/X, Google/YouTube, TikTok, Pinterest, Threads, Mastodon routes in `api-server/src/routes/oauth.ts`; Facebook already live
- **Billing page** (`/billing`) — plan comparison, Stripe checkout/portal (requires STRIPE_SECRET_KEY env var)
- **Accounts page** — all 10 platforms shown with OAuth connect buttons; manual entry for Bluesky/Mastodon
- Visual content calendar
- AI content generation via AI Studio (caption gen, hashtag gen, rephrase) — uses Groq; model configurable via admin
- Analytics dashboard with recharts
- Multi-workspace/team management
- Media library
- Post templates
- Scheduling queue
- **Settings page** (`/settings`): 5 tabs — Profile, Security (password change), Workspace, Notifications, Billing
- **Admin panel** (`/admin`): 5 tabs — Overview stats, User management, AI Config (model/token limits), AI Usage logs, System Health
- **Facebook/Meta OAuth**: Real OAuth 2.0 flow with long-lived token exchange and page selection
- **AI usage logging**: Every AI generation logged to `ai_usage_logs` table with model, tokens, prompt type
- **Workspace indicator in sidebar**: Shows current workspace name, links to workspace settings

## Authentication

- Custom HMAC token auth (no sessions/cookies)
- Token stored in localStorage as `smapp_token`
- `setAuthTokenGetter(getToken)` wires token getter into the API client's custom fetch
- Demo account: `demo@postscheduler.com` / `Demo1234!`
- Login endpoint: `POST /api/auth/login` → returns `{ user, token }`

## API Base URL

The generated OpenAPI client already includes `/api/` in every path (e.g., `/api/auth/login`).
`setBaseUrl("")` is called so no prefix is prepended — paths resolve relative to the current domain via Replit proxy.

## Structure

```text
artifacts-monorepo/
├── artifacts/
│   ├── api-server/           # Express 5 API server
│   └── social-media-app/     # React + Vite frontend (PostFlow)
├── lib/
│   ├── api-spec/             # OpenAPI spec + Orval codegen config
│   ├── api-client-react/     # Generated React Query hooks + custom-fetch
│   ├── api-zod/              # Generated Zod schemas from OpenAPI
│   └── db/                   # Drizzle ORM schema + DB connection
├── scripts/                  # Utility scripts (seed, etc.)
├── pnpm-workspace.yaml
├── tsconfig.base.json
├── tsconfig.json
└── package.json
```

## TypeScript & Composite Projects

Every package extends `tsconfig.base.json` which sets `composite: true`. The root `tsconfig.json` lists all packages as project references.

- **Always typecheck from the root** — run `pnpm run typecheck` (which runs `tsc --build --emitDeclarationOnly`).
- **`emitDeclarationOnly`** — we only emit `.d.ts` files during typecheck; actual JS bundling handled by esbuild/tsx/vite.
- **Project references** — when package A depends on package B, A's `tsconfig.json` must list B in its `references` array.

## Root Scripts

- `pnpm run build` — runs `typecheck` first, then recursively runs `build` in all packages that define it
- `pnpm run typecheck` — runs `tsc --build --emitDeclarationOnly` using project references

## Packages

### `artifacts/api-server` (`@workspace/api-server`)

Express 5 API server. Routes live in `src/routes/` and use `@workspace/api-zod` for request and response validation and `@workspace/db` for persistence.

- Entry: `src/index.ts` — reads `PORT`, starts Express
- App setup: `src/app.ts` — mounts CORS, JSON/urlencoded parsing, routes at `/api`
- Health check: `GET /api/healthz`
- Auth: `src/lib/auth.ts` — HMAC token generation/verification with `SESSION_SECRET`, `requireAuth` middleware
- Routes: auth, posts, social-accounts, analytics, campaigns, workspaces, team, media, templates, ai, dashboard
- Depends on: `@workspace/db`, `@workspace/api-zod`
- Dev: `pnpm --filter @workspace/api-server run dev`
- Build: `pnpm --filter @workspace/api-server run build` → `dist/index.cjs`

### `artifacts/social-media-app` (`@workspace/social-media-app`)

React + Vite frontend. All pages in `src/pages/`, sidebar + layout in `src/components/layout/`.

- Entry: `src/index.tsx` → `src/App.tsx`
- Router: wouter with `WouterRouter base={import.meta.env.BASE_URL}`
- API client setup: `src/lib/api.ts` — calls `setBaseUrl("")` and `setAuthTokenGetter(getToken)`
- Pages: login, dashboard, posts, calendar, analytics, accounts, campaigns, media, templates, team, ai-studio, not-found
- Sidebar nav: Dashboard, Posts, Calendar, Analytics, Accounts, Campaigns, Media, Templates, Team, AI Studio
- Token key: `smapp_token` in localStorage
- Auth guard: `AuthGuard` component wraps protected routes

### `lib/db` (`@workspace/db`)

- `src/schema/`: users, workspaces, workspace_members, social_accounts, posts, campaigns, media, templates tables
- Dev: `pnpm --filter @workspace/db run push` (drizzle-kit push)
- Seed: `pnpm --filter @workspace/scripts run seed` — creates demo account, 3 social accounts, 1 campaign, sample posts, 2 templates

### `lib/api-spec` (`@workspace/api-spec`)

- OpenAPI spec: `openapi.yaml` (server base URL: `/api`)
- Codegen: `pnpm --filter @workspace/api-spec run codegen`
- Output: `lib/api-client-react/src/generated/api.ts` and `lib/api-zod/src/generated/api.ts`

### `lib/api-client-react` (`@workspace/api-client-react`)

- Generated React Query hooks (e.g. `useListPosts`, `useCreatePost`, `useAiGenerateCaption`, `useAiGenerateHashtags`, `useAiRephrase`)
- Custom fetch at `src/custom-fetch.ts` — handles base URL, bearer auth token getter, JSON parsing
- Exports `setBaseUrl` and `setAuthTokenGetter` for configuration

### `scripts` (`@workspace/scripts`)

- `src/seed.ts` — seeds the dev DB with demo data

## Import Paths

- `cn` utility: `@/lib/utils`
- Toast hook: `@/hooks/use-toast`
- UI components: `@/components/ui/*`
- API helpers: `@/lib/api`
- Platform utils: `@/lib/platform-utils`

## Routing

- `/` — public landing page (or redirects to `/dashboard` if authenticated)
- `/login` — login page
- `/dashboard` — main dashboard (auth required)
- `/composer` — post composer (auth required)
- `/billing` — billing/subscription page (auth required)
- All other routes — auth required, listed in sidebar

## Sidebar Nav

Dashboard, Composer, Posts, Calendar, Analytics, Accounts, Campaigns, Media, Templates, Team, AI Studio, Billing, Settings, Admin Panel (admin only)

## Environment Variables

- `DATABASE_URL` — PostgreSQL connection string (auto-provided by Replit)
- `SESSION_SECRET` — HMAC signing secret for tokens
- `PORT` — assigned by Replit per artifact
- `BASE_PATH` — base path for Vite frontend (assigned by Replit)
- **Stripe** (optional — billing page works without these but checkout requires them):
  - `STRIPE_SECRET_KEY` — from Stripe Dashboard → Developers → API keys
  - `STRIPE_WEBHOOK_SECRET` — from Stripe Dashboard → Developers → Webhooks
  - `STRIPE_PRO_MONTHLY_PRICE_ID`, `STRIPE_PRO_ANNUAL_PRICE_ID`
  - `STRIPE_ENTERPRISE_MONTHLY_PRICE_ID`, `STRIPE_ENTERPRISE_ANNUAL_PRICE_ID`
- **OAuth platforms** (optional — accounts page shows connect buttons; OAuth requires these):
  - `LINKEDIN_CLIENT_ID`, `LINKEDIN_CLIENT_SECRET`
  - `TWITTER_CLIENT_ID`, `TWITTER_CLIENT_SECRET`
  - `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`
  - `TIKTOK_CLIENT_KEY`, `TIKTOK_CLIENT_SECRET`
  - `PINTEREST_CLIENT_ID`, `PINTEREST_CLIENT_SECRET`
  - `FACEBOOK_APP_ID`, `FACEBOOK_APP_SECRET` (already live)
  - Also configurable via Admin Panel → AI Config tab

## Media Upload Pipeline

Files attached to posts are uploaded to Google Cloud Storage (via Replit Object Storage) before the post is submitted. The flow:

1. User selects files in Composer or Bulk Schedule
2. Frontend requests a presigned PUT URL from `POST /api/storage/uploads/request-url`
3. File is PUT directly to GCS via the presigned URL
4. The returned `objectPath` (e.g. `/objects/uploads/<uuid>`) is served publicly via `GET /api/storage/objects/<path>`
5. The full public URL (`https://<domain>/api/storage/objects/<path>`) is included as `mediaUrls` in the post payload
6. The publisher uses this URL when calling Facebook Photos API / Instagram Media Container / LinkedIn

Object storage env vars (auto-set by Replit Object Storage setup):
- `DEFAULT_OBJECT_STORAGE_BUCKET_ID`
- `PUBLIC_OBJECT_SEARCH_PATHS`
- `PRIVATE_OBJECT_DIR`

Hook: `artifacts/social-media-app/src/hooks/use-media-upload.ts`
Routes: `artifacts/api-server/src/routes/storage.ts`
Library: `artifacts/api-server/src/lib/objectStorage.ts`, `objectAcl.ts`

## Note: Stripe Integration

Stripe Replit integration was dismissed by user. To enable real billing, add `STRIPE_SECRET_KEY` and related price IDs as environment secrets. The billing routes (`/api/billing/checkout`, `/api/billing/portal`) will automatically pick them up — no code changes needed.

## Note: AI Content Generation

AI uses OpenRouter free models with a fallback chain. All models attempted (in order):
`meta-llama/llama-3.2-3b-instruct:free`, `microsoft/phi-3-mini-128k-instruct:free`, `qwen/qwen-2-7b-instruct:free`, `google/gemma-2-9b-it:free`, `deepseek/deepseek-r1-distill-qwen-1.5b:free`, `mistralai/mistral-nemo:free`, `google/gemini-2.0-flash-exp:free`.
If all fail (rate limited/unavailable), generation returns `[AI generation failed...]`. Configure in Admin Panel → AI Config. Add your own OpenRouter API key for reliable access.
