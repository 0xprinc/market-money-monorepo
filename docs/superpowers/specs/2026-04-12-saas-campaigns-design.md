# SaaS Management & Campaign Types — Design Spec
**Date:** 2026-04-12  
**Status:** Approved

---

## Overview

Extend MarketMoney with a first-class SaaS management flow and two distinct campaign types. Owners manage their SaaS products and campaigns through new owner-only pages. Public users discover SaaS products and participate in campaigns via enriched public pages.

The existing `/sources` and `/campaigns` pages are left untouched.

---

## Routes

| Route | Page | Auth |
|---|---|---|
| `/my-saas` | MySaasPage — list all owner SaaS + create form | Owner |
| `/my-saas/:id` | MySaasDetailPage — edit SaaS + manage campaigns | Owner |
| `/my-saas/:saasId/campaigns/:id` | CampaignManagePage — edit campaign + manage codes | Owner |
| `/saas/:id` | SaasProfile — enriched public product page | Public |
| `/campaign/:id` | CampaignDetailPage — public campaign detail + claim/feedback | Public |

---

## Data Model Changes

### Migration: extend `products` table

```sql
ALTER TABLE products
  ADD COLUMN tagline            TEXT,
  ADD COLUMN target_customers   TEXT,
  ADD COLUMN problems_solved    TEXT,
  ADD COLUMN pricing_tiers      JSONB NOT NULL DEFAULT '[]',
  ADD COLUMN social_links       JSONB NOT NULL DEFAULT '[]',
  ADD COLUMN contact_email      TEXT;
```

`pricing_tiers` shape: `[{ name: string, price: string, description: string }]`  
`social_links` shape: `[{ platform: string, url: string }]`  
`contact_email` is **never returned in public API responses**.

### Migration: extend `campaigns` table

```sql
CREATE TYPE campaign_type AS ENUM ('x_post', 'feedback');

ALTER TABLE campaigns
  ADD COLUMN campaign_type      campaign_type NOT NULL DEFAULT 'x_post',
  ADD COLUMN campaign_name      TEXT,
  ADD COLUMN campaign_objective TEXT,
  ADD COLUMN required_keywords  TEXT[] NOT NULL DEFAULT '{}';
```

### New table: `feedback_questions`

```sql
CREATE TABLE feedback_questions (
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  campaign_id    UUID NOT NULL REFERENCES campaigns(id) ON DELETE CASCADE,
  question_type  TEXT NOT NULL CHECK (question_type IN ('text', 'mcq', 'integer')),
  question       TEXT NOT NULL,
  options        TEXT[] NOT NULL DEFAULT '{}',  -- for MCQ
  min_val        INTEGER,                        -- for integer
  max_val        INTEGER,                        -- for integer
  display_order  INTEGER NOT NULL DEFAULT 0,
  created_at     TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_feedback_questions_campaign ON feedback_questions(campaign_id);
```

### New table: `feedback_claims`

```sql
CREATE TABLE feedback_claims (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  campaign_id     UUID NOT NULL REFERENCES campaigns(id) ON DELETE CASCADE,
  user_id         UUID NOT NULL REFERENCES owners(id) ON DELETE CASCADE,
  coupon_code_id  UUID REFERENCES campaign_codes(id),
  claimed_at      TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(campaign_id, user_id)
);
```

Feedback answers are **never stored**. On valid submission: answers are emailed to the SaaS `contact_email`, a code is assigned via the existing `assignCouponCode()` mechanism, and a `feedback_claims` row is inserted. The payload is then discarded.

---

## Campaign Types

### X Post Campaign

Fields:
- `campaign_name` (text)
- `campaign_objective` (text)
- `which_saas` (dropdown, pre-filled when created from `/my-saas/:id`)
- `required_keywords` (comma-separated, post must contain at least one)
- `required_hashtags` (toggle, default off → text field when on)
- `required_mentions` (toggle, default off → text field when on, stores as `required_mentions[]`)
- Verification thresholds: independent toggles for **likes**, **replies**, **impressions** — each with a numeric input when toggled on. At least one must be enabled. Note: impressions are not available on X Basic API tier; if an owner enables the impressions threshold, the backend should surface a clear error or skip that metric gracefully until a higher tier is active.
- `starts_at` / `ends_at` (date pickers, "Today" shortcut on start)
- `max_redemptions` (optional)
- Discount codes (text area — one per line or JSON array `["code1","code2"]`)

Claim flow: user pastes tweet URL → X connection checked on submit → backend verifies metrics against thresholds → code assigned on approval.

### Visit Website & Feedback Campaign

Fields:
- `campaign_name` (text)
- `campaign_objective` (text)
- `which_saas` (dropdown, pre-filled from `/my-saas/:id`)
- Feedback questions builder — owner adds N questions, each with:
  - Type: `text` | `mcq` | `integer`
  - Question text
  - If `mcq`: add/remove option strings
  - If `integer`: min and max values
  - Drag-to-reorder (or up/down buttons if drag is complex)
- "Allow user to add a custom question?" toggle — if on, a free-text field appears at the bottom of the feedback form for the end user
- "Any extra instructions for participants?" toggle — if on, a text area for the owner to write extra notes shown at the top of the campaign page
- `starts_at` / `ends_at`
- `max_redemptions` (optional)
- Discount codes (same as above)

Claim flow: user visits product URL → fills feedback form → submits → LLM validates answers are genuine and relevant to the product → if valid, code assigned immediately and answers emailed to `contact_email` → if invalid, rejection message shown inline.

X account connection is **not required** for feedback campaigns.

---

## Page Designs

### `/my-saas` — MySaasPage

Visual style: `bg-brand-bone`, `InnerNav`, `inner-*` CSS classes (matches SourcesPage pattern).

**List view:**
- Header: "Your SaaS." with "Add a SaaS" button top-right
- Each SaaS: index number, initial avatar, name + tagline, campaign count badge, "Manage →" link to `/my-saas/:id`
- Border-separated rows (same as SourcesPage)

**Create form** (inline toggle, same pattern as SourcesPage):
- Name + tagline (2-col grid)
- Target customers + problems solved (2-col grid)
- Description (textarea)
- Pricing tiers builder: add/remove rows of `{tier name, price, description}`
- Website URL
- Contact email — with note: "Private — never shown publicly. Used to receive campaign feedback."
- Social links: platform label + URL pairs (same as existing SourcesPage links pattern)
- Submit: "Save SaaS →"

---

### `/my-saas/:id` — MySaasDetailPage

- Same form as MySaasPage create, pre-filled and editable
- "Save changes" + "Delete SaaS" buttons
- Horizontal rule separator
- **Campaigns section:**
  - Section label: "Campaigns for [SaaS Name]"
  - Campaign list rows: index, campaign name, type badge (`X POST` / `FEEDBACK`), status badge, redemption count, "Manage →" link to `/my-saas/:saasId/campaigns/:id`
  - "New campaign" button → shows campaign type selector: two option cards — "X Post Campaign" and "Visit & Feedback Campaign"
  - Selecting a type expands its form inline below the list
  - On submit, new campaign added to the list

---

### `/my-saas/:saasId/campaigns/:id` — CampaignManagePage

- Back link: "← [SaaS Name]" to `/my-saas/:saasId`
- Campaign name as page heading
- Type badge (`X POST` / `FEEDBACK`)
- Status badge + pause/resume toggle button

**Edit form** — same fields as creation form for the respective campaign type, pre-filled.  
"Save changes" button.

**Discount codes section:**
- Stats bar: "X codes available · Y claimed"
- Existing codes table: code string, status (claimed/unclaimed), claimed date if applicable
- Add codes area:
  - Text area: paste one per line or JSON array format
  - "Add codes" button
  - Helper text: "One per line, or paste as [\"code1\",\"code2\"]"

---

### `/saas/:id` — SaasProfile (enrich existing)

Extend the existing dark (`bg-brand-black`, `text-brand-bone`) layout.

**Left column additions** (below product name and URL):
- Tagline — displayed as an italic subtitle below the name
- Horizontal rule
- "Who it's for" section label + target customers text
- "What it solves" section label + problems solved text
- Pricing tiers — small card grid: each tier shows name, price (bold), description
- Social links row — platform labels as mono caps links

**Right column** (unchanged): active campaigns, each linked to `/campaign/:id`.

---

### `/campaign/:id` — CampaignDetailPage

**Shared top:**
- Back link: "← [SaaS Name]" to `/saas/:product_id`
- Campaign name as page heading
- Objective text
- Type badge
- Discount preview (large number + unit)

**X Post variant body:**
- "How to qualify" steps list (keywords, hashtags, mentions, per-metric thresholds)
- Dates + slots remaining
- Claim form: tweet URL input → "Submit" (checks X connection on click; prompts connect if missing)

**Feedback variant body:**
- Step 1: "Visit [product name]" — prominent external link button to product URL
- Step 2: Rendered feedback form
  - Each question rendered per type: text → `<textarea>`, mcq → radio buttons or checkboxes, integer → range slider with numeric display
  - If owner enabled custom question: free-text field at bottom labeled "Anything else you'd like to add?"
  - If owner added extra instructions: shown as a callout at top
- Dates + slots remaining
- "Submit feedback" button → inline loading state → show code on success, error message on LLM rejection
- X connection **not** required

---

## Backend: New API Endpoints

| Method | Path | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/my-saas` | Owner | List owner's SaaS products |
| `POST` | `/api/my-saas` | Owner | Create SaaS |
| `GET` | `/api/my-saas/:id` | Owner | Get single SaaS (includes contact_email) |
| `PUT` | `/api/my-saas/:id` | Owner | Update SaaS |
| `DELETE` | `/api/my-saas/:id` | Owner | Delete SaaS |
| `GET` | `/api/my-saas/:id/campaigns` | Owner | List campaigns for a SaaS |
| `POST` | `/api/campaigns/:id/feedback` | User | Submit feedback response |
| `GET` | `/api/campaigns/:id/questions` | Public | Get feedback questions for a campaign |
| `GET` | `/api/campaigns/:id` | Public | Get public campaign detail |
| `POST` | `/api/campaigns/:id/codes` | Owner | Add discount codes to a campaign |
| `GET` | `/api/campaigns/:id/codes` | Owner | List codes + claimed status |

---

## LLM Validation (Feedback Campaign)

On `POST /api/campaigns/:id/feedback`:
1. Load the campaign's `feedback_questions` and the product's `name`, `tagline`, `problems_solved` from DB
2. Send to LLM: questions + answers + product context
3. Prompt: "Given this product description, are these answers genuine, specific, and relevant? Answer YES or NO with a brief reason."
4. If YES → assign code via `assignCouponCode()`, insert `feedback_claims` row, email answers + user identity to `contact_email`, return code to client
5. If NO → return 422 with the LLM's rejection reason shown to user

---

## Visual Design System

All new owner pages follow the existing **Layer 1 inner-page** pattern from `design.md`:
- Background: `bg-brand-bone`
- Nav: `InnerNav` component with `bgClass="bg-brand-bone"`
- Typography: `font-display italic font-black` for headings, `inner-label` for section overlines, `font-mono text-xs` for metadata
- Form inputs: `inner-field inner-field-bone`
- Buttons: `inner-btn inner-btn-solid`, `inner-btn inner-btn-outline`, `inner-btn inner-btn-danger`
- Dividers: `inner-rule`
- Spacing: `py-section-md` page padding, `gap-8` between form sections

Public pages (`/saas/:id`, `/campaign/:id`) use the existing dark scheme: `bg-brand-black text-brand-bone`.

---

## Out of Scope

- Analytics / campaign performance dashboard
- LLM provider selection (implementation detail for backend)
- Email template design (plain-text email is acceptable for v1)
- Drag-to-reorder for feedback questions (up/down buttons are sufficient for v1)
