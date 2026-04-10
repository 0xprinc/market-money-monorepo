# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**MarketMoney** is a marketplace platform where microsaas owners run engagement-based discount campaigns. Users post about a SaaS product on X (Twitter), hit a configured engagement threshold, and earn a unique coupon code.

Two actor types:
- **SaaS Owners** — register products, configure campaigns, upload coupon code batches (CSV)
- **End Users** — browse campaigns, connect X account, submit tweet URLs, claim coupon codes

## Commands

### Backend (`backend/`)
```bash
npm install
cp .env.example .env          # fill in env vars
npm run migrate               # run DB migrations (also runs on dev start)
npm run dev                   # start dev server with hot reload (port 3001)
npm run build                 # compile TypeScript
npm run lint                  # type-check only
```

### Frontend (`frontend/`)
```bash
npm install
cp .env.example .env          # set VITE_API_BASE_URL if needed
npm run dev                   # start Vite dev server (port 5173, proxies /api to :3001)
npm run build                 # type-check + production build
npm run lint                  # type-check only
```

## Architecture

### Tech Stack
- **Frontend**: React 18 + TypeScript + Vite + TailwindCSS v3 + React Router v6
- **Backend**: Node.js + TypeScript + Express
- **Database**: PostgreSQL
- **Auth**: Email magic link (owners) + X OAuth 2.0 PKCE (users)
- **Background job**: node-cron polls pending claims every 30 min

### Backend Structure

```
backend/src/
├── config/index.ts       — validates all env vars with Zod on startup; process exits if invalid
├── db/
│   ├── client.ts         — pg Pool singleton (import everywhere)
│   ├── migrate.ts        — reads SQL files in order, tracks in schema_migrations table
│   └── migrations/       — 000–007 SQL files; idempotent via IF NOT EXISTS + ON CONFLICT
├── lib/
│   ├── jwt.ts            — sign/verify owner JWT, user JWT, and PKCE state JWT (3 separate helpers)
│   ├── pkce.ts           — generateCodeVerifier() + generateCodeChallenge()
│   ├── mailer.ts         — nodemailer wrapper (magic link, claim approved, campaign paused)
│   └── xapi.ts           — X API v2 client: getTweet, getXUser, exchangeCodeForToken, buildAuthorizeUrl
├── middleware/
│   ├── requireOwner.ts   — verifies owner JWT, attaches req.owner
│   ├── requireUser.ts    — verifies user JWT, attaches req.currentUser
│   └── errorHandler.ts   — AppError class + global Express error handler
├── services/             — all business logic lives here; routes are thin
│   ├── ownerService.ts
│   ├── magicLinkService.ts
│   ├── userService.ts
│   ├── productService.ts
│   ├── campaignService.ts
│   ├── claimService.ts   — critical: contains assignCouponCode() with FOR UPDATE SKIP LOCKED
│   └── marketplaceService.ts
├── routes/               — thin handlers: parse/validate, call service, return JSON
│   ├── auth.ts           — /api/auth/*
│   ├── oauth.ts          — /api/oauth/*
│   ├── products.ts       — /api/products (owner auth)
│   ├── campaigns.ts      — /api/campaigns (owner auth)
│   ├── claims.ts         — /api/claims (user auth)
│   ├── marketplace.ts    — /api/marketplace (public)
│   └── index.ts          — mounts all routers
├── workers/
│   └── claimPoller.ts    — node-cron job; checks pending claims against X API every 30 min
├── app.ts                — Express factory (CORS, JSON body, routes, error handler)
└── index.ts              — runs migrations, starts poller, listens on PORT
```

### Frontend Structure

```
frontend/src/
├── api/                  — typed fetch wrappers; ownerFetch/userFetch/publicFetch from client.ts
├── contexts/             — OwnerAuthContext + UserAuthContext (separate JWT namespaces)
├── components/
│   ├── ui/               — Button, Input, Badge, Card (primitives)
│   ├── layout/Navbar.tsx
│   ├── CampaignCard.tsx
│   ├── ClaimForm.tsx
│   ├── CouponDisplay.tsx
│   └── CodeUploadForm.tsx
└── pages/
    ├── Marketplace.tsx        — /
    ├── CampaignDetail.tsx     — /campaign/:id
    ├── AuthCallback.tsx       — /auth/callback  ← reads token from URL fragment (#token=...)
    ├── VerifyMagicLink.tsx    — /verify?token=...
    ├── UserDashboard.tsx      — /dashboard
    ├── OwnerLogin.tsx         — /owner/login
    ├── OwnerDashboard.tsx     — /owner/dashboard
    ├── ProductNew.tsx         — /owner/products/new
    ├── CampaignNew.tsx        — /owner/campaigns/new
    └── CampaignManage.tsx     — /owner/campaigns/:id
```

### Critical Implementation Details

**X OAuth 2.0 PKCE flow**
- `GET /api/oauth/authorize` → backend generates `code_verifier`, signs it as a JWT (5 min TTL, `PKCE_STATE_SECRET`) → sends as `state` param to X
- X redirects to `GET /api/oauth/callback?code=...&state=<jwt>` → backend verifies state JWT, extracts `code_verifier`, exchanges `code` for access token, upserts user, issues app JWT
- Backend redirects to `FRONTEND_URL/auth/callback#token=<jwt>` — **token in fragment, not query string**
- `AuthCallback.tsx` reads `window.location.hash` to extract the token

**Coupon code assignment (race-condition safe)**
- `assignCouponCode()` in `claimService.ts` uses a DB transaction with `SELECT ... FOR UPDATE SKIP LOCKED` to atomically lock and claim one code
- Also increments `campaigns.redemption_count` in the same transaction
- If no codes left → auto-pauses campaign and emails owner

**Magic link security**
- Raw token is emailed; only the SHA-256 hash is stored in DB (`token_hash` column)
- On verify: hash incoming token, look up by hash, check `used_at IS NULL` and `expires_at > now`

**Background poller**
- Runs every 30 min; queries claims where `last_checked_at < NOW() - INTERVAL '29 minutes'`
- Updates `last_checked_at` immediately before the X API call to prevent double-processing on overlapping runs
- Gracefully handles X API 429 (rate limit) by leaving claim PENDING for next cycle

**JWT dual-type architecture**
- Owner JWT payload: `{ sub, type: "owner", email }` — verified by `requireOwner` middleware
- User JWT payload: `{ sub, type: "user", x_username }` — verified by `requireUser` middleware
- Both signed with `JWT_SECRET`; middleware checks `type` field to prevent privilege escalation
- Frontend stores tokens in `localStorage` under `mm_owner_token` and `mm_user_token` separately

**X API limitations**
- Impression counts are NOT available on X Basic tier — `impressions` is excluded from `engagement_type` enum
- All tweet lookups use the app bearer token (`X_BEARER_TOKEN`), not user access tokens
- Rate limits: ~15 tweet lookups per 15 min on Basic; the poller adds 500ms delay between requests

### Database Schema Key Points

- `campaign_codes`: partial index on `claimed_by IS NULL` for fast unclaimed code lookup
- `claims`: `UNIQUE(campaign_id, user_id)` — one claim per user per campaign enforced at DB level
- `magic_link_tokens`: stores `token_hash` (SHA-256 hex), never the raw token
- PostgreSQL ENUMs for `engagement_type`, `discount_type`, `campaign_status`, `claim_status` etc.

### Environment Variables

See `backend/.env.example` for the full list. Required:
- `DATABASE_URL`, `JWT_SECRET` (≥32 chars), `PKCE_STATE_SECRET`
- `X_BEARER_TOKEN`, `X_CLIENT_ID`, `X_CLIENT_SECRET`, `X_CALLBACK_URL`
- SMTP credentials for magic link + notification emails
- `FRONTEND_URL` (used in CORS, email links, OAuth redirect)
