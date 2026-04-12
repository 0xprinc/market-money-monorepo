# SaaS Management & Campaign Types — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a full SaaS management flow, two campaign types (X post and visit+feedback), individual SaaS/campaign pages, and LLM-validated feedback submission.

**Architecture:** Extend the existing `products` and `campaigns` tables with new columns; add two new tables (`feedback_questions`, `feedback_claims`); add new backend routes for feedback submission and feedback question management; build new owner pages (`/my-saas`, `/my-saas/:id`, `/my-saas/:saasId/campaigns/:id`) and public pages (`/campaign/:id`) following the existing `inner-*` CSS design system.

**Tech Stack:** Node/Express/PostgreSQL/Zod (backend) · React 18/TypeScript/Vite/TailwindCSS/React Router v6 (frontend) · `@anthropic-ai/sdk` for LLM feedback validation · `nodemailer` (already installed) for feedback emails.

---

## File Map

### Backend — new files
| File | Responsibility |
|---|---|
| `backend/src/db/migrations/010_extend_products.sql` | Add tagline, target_customers, problems_solved, pricing_tiers, social_links, contact_email to products |
| `backend/src/db/migrations/011_extend_campaigns.sql` | Add campaign_type enum, campaign_name, campaign_objective, required_keywords to campaigns |
| `backend/src/db/migrations/012_feedback_tables.sql` | Create feedback_questions and feedback_claims tables |
| `backend/src/lib/llm.ts` | Thin Anthropic SDK wrapper — validateFeedback() only |
| `backend/src/services/feedbackService.ts` | validate → email owner → assign code → insert feedback_claim |

### Backend — modified files
| File | Changes |
|---|---|
| `backend/src/types/index.ts` | Add PricingTier, SocialLink, FeedbackQuestion; extend Product, Campaign |
| `backend/src/config/index.ts` | Add OPENROUTER_API_KEY (optional) |
| `backend/.env.example` | Add OPENROUTER_API_KEY comment |
| `backend/src/lib/llm.ts` | OpenRouter fetch wrapper — validateFeedback() via deepseek/deepseek-v3-2 |
| `backend/src/services/productService.ts` | createProduct/updateProduct accept new fields; strip contact_email from public responses |
| `backend/src/routes/products.ts` | Extend Zod schema for new product fields |
| `backend/src/services/campaignService.ts` | createCampaign/updateCampaign accept new fields; add listProductCampaigns, getCampaignCodes, upsertFeedbackQuestions, getFeedbackQuestions |
| `backend/src/routes/campaigns.ts` | Add GET /:id/codes, GET /product/:productId, PUT /:id (full update), GET+PUT /:id/questions |
| `backend/src/services/marketplaceService.ts` | Include new fields + questions in getPublicCampaign response |
| `backend/src/lib/mailer.ts` | Add sendFeedbackToOwner() |
| `backend/src/routes/index.ts` | Mount new feedback router |

### Frontend — new files
| File | Responsibility |
|---|---|
| `frontend/src/api/feedback.ts` | submitFeedback, getFeedbackQuestions |
| `frontend/src/components/campaigns/CampaignTypeSelector.tsx` | Two-card UI to pick x_post vs feedback |
| `frontend/src/components/campaigns/FeedbackQuestionsBuilder.tsx` | Owner UI to add/edit/reorder questions |
| `frontend/src/components/campaigns/DiscountCodesManager.tsx` | Add codes + view claimed/available stats |
| `frontend/src/components/campaigns/FeedbackFormRenderer.tsx` | Renders feedback questions for end users |
| `frontend/src/components/campaigns/XPostCampaignForm.tsx` | Full form for x_post campaign (create + edit) |
| `frontend/src/components/campaigns/FeedbackCampaignForm.tsx` | Full form for feedback campaign (create + edit) |
| `frontend/src/pages/MySaasPage.tsx` | Owner SaaS list + inline create form |
| `frontend/src/pages/MySaasDetailPage.tsx` | Edit SaaS + campaigns list + inline create campaign |
| `frontend/src/pages/MySaasCampaignManagePage.tsx` | Owner: edit campaign fields + manage codes |
| `frontend/src/pages/CampaignDetailPage.tsx` | Public: view campaign + claim/feedback form |

### Frontend — modified files
| File | Changes |
|---|---|
| `frontend/src/types/index.ts` | Add PricingTier, SocialLink, FeedbackQuestion; extend Product, Campaign, MarketplaceCampaign |
| `frontend/src/api/products.ts` | createProduct/updateProduct accept new fields |
| `frontend/src/api/campaigns.ts` | createCampaign/updateCampaign with new fields; add getCampaignCodes, listProductCampaigns, upsertFeedbackQuestions |
| `frontend/src/pages/SaasProfile.tsx` | Render tagline, target, problems, pricing tiers, social links |
| `frontend/src/App.tsx` | Add new routes |

---

## Phase 1: Database Migrations

### Task 1: Extend products table

**Files:**
- Create: `backend/src/db/migrations/010_extend_products.sql`

- [ ] **Step 1: Write migration file**

```sql
-- 010_extend_products.sql
ALTER TABLE products
  ADD COLUMN IF NOT EXISTS tagline           TEXT,
  ADD COLUMN IF NOT EXISTS target_customers  TEXT,
  ADD COLUMN IF NOT EXISTS problems_solved   TEXT,
  ADD COLUMN IF NOT EXISTS pricing_tiers     JSONB NOT NULL DEFAULT '[]',
  ADD COLUMN IF NOT EXISTS social_links      JSONB NOT NULL DEFAULT '[]',
  ADD COLUMN IF NOT EXISTS contact_email     TEXT;
```

- [ ] **Step 2: Run migration**

```bash
cd backend && npm run migrate
```

Expected: `[migrate] Applied: 010_extend_products.sql`

- [ ] **Step 3: Verify columns exist**

```bash
psql $DATABASE_URL -c "\d products"
```

Expected: tagline, target_customers, problems_solved, pricing_tiers, social_links, contact_email columns present.

- [ ] **Step 4: Commit**

```bash
git add backend/src/db/migrations/010_extend_products.sql
git commit -m "feat(db): extend products table with rich SaaS fields"
```

---

### Task 2: Extend campaigns table and add feedback tables

**Files:**
- Create: `backend/src/db/migrations/011_extend_campaigns.sql`
- Create: `backend/src/db/migrations/012_feedback_tables.sql`

- [ ] **Step 1: Write campaigns extension migration**

```sql
-- 011_extend_campaigns.sql
DO $$ BEGIN
  CREATE TYPE campaign_type AS ENUM ('x_post', 'feedback');
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

ALTER TABLE campaigns
  ADD COLUMN IF NOT EXISTS campaign_type      campaign_type NOT NULL DEFAULT 'x_post',
  ADD COLUMN IF NOT EXISTS campaign_name      TEXT,
  ADD COLUMN IF NOT EXISTS campaign_objective TEXT,
  ADD COLUMN IF NOT EXISTS required_keywords  TEXT[] NOT NULL DEFAULT '{}';
```

- [ ] **Step 2: Write feedback tables migration**

```sql
-- 012_feedback_tables.sql
CREATE TABLE IF NOT EXISTS feedback_questions (
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  campaign_id    UUID NOT NULL REFERENCES campaigns(id) ON DELETE CASCADE,
  question_type  TEXT NOT NULL CHECK (question_type IN ('text', 'mcq', 'integer')),
  question       TEXT NOT NULL,
  options        TEXT[] NOT NULL DEFAULT '{}',
  min_val        INTEGER,
  max_val        INTEGER,
  display_order  INTEGER NOT NULL DEFAULT 0,
  created_at     TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_feedback_questions_campaign
  ON feedback_questions(campaign_id, display_order);

CREATE TABLE IF NOT EXISTS feedback_claims (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  campaign_id     UUID NOT NULL REFERENCES campaigns(id) ON DELETE CASCADE,
  user_id         UUID NOT NULL REFERENCES owners(id) ON DELETE CASCADE,
  coupon_code_id  UUID REFERENCES campaign_codes(id),
  claimed_at      TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(campaign_id, user_id)
);

CREATE INDEX IF NOT EXISTS idx_feedback_claims_campaign
  ON feedback_claims(campaign_id);
```

- [ ] **Step 3: Run migrations**

```bash
cd backend && npm run migrate
```

Expected: `[migrate] Applied: 011_extend_campaigns.sql` then `[migrate] Applied: 012_feedback_tables.sql`

- [ ] **Step 4: Verify**

```bash
psql $DATABASE_URL -c "\d campaigns" && psql $DATABASE_URL -c "\d feedback_questions" && psql $DATABASE_URL -c "\d feedback_claims"
```

Expected: all three tables show the correct columns.

- [ ] **Step 5: Commit**

```bash
git add backend/src/db/migrations/011_extend_campaigns.sql backend/src/db/migrations/012_feedback_tables.sql
git commit -m "feat(db): add campaign_type, feedback_questions, feedback_claims"
```

---

## Phase 2: Backend Types, Config, and Product Layer

### Task 3: Backend types + config (OpenRouter)

**Files:**
- Modify: `backend/src/types/index.ts`
- Modify: `backend/src/config/index.ts`
- Modify: `backend/.env.example`

No new npm packages needed — LLM calls use Node's native `fetch` against the OpenRouter API (`https://openrouter.ai/api/v1/chat/completions`).

- [ ] **Step 1: Add new interfaces to `backend/src/types/index.ts`**

Add after the existing `import` block (at the top of the file, before `Owner`):

```typescript
export interface PricingTier {
  name: string;
  price: string;
  description: string;
}

export interface SocialLink {
  platform: string;
  url: string;
}

export interface FeedbackQuestion {
  id: string;
  campaign_id: string;
  question_type: 'text' | 'mcq' | 'integer';
  question: string;
  options: string[];
  min_val: number | null;
  max_val: number | null;
  display_order: number;
  created_at: Date;
}

export interface FeedbackClaim {
  id: string;
  campaign_id: string;
  user_id: string;
  coupon_code_id: string | null;
  claimed_at: Date;
}
```

- [ ] **Step 3: Extend the `Product` interface in `backend/src/types/index.ts`**

Replace the existing `Product` interface:

```typescript
export interface Product {
  id: string;
  owner_id: string;
  name: string;
  url: string;
  description: string | null;
  logo_url: string | null;
  tagline: string | null;
  target_customers: string | null;
  problems_solved: string | null;
  pricing_tiers: PricingTier[];
  social_links: SocialLink[];
  contact_email: string | null;
  created_at: Date;
}
```

- [ ] **Step 4: Add `CampaignType` and extend `Campaign` in `backend/src/types/index.ts`**

Add `CampaignType` alongside the other type aliases:

```typescript
export type CampaignType = 'x_post' | 'feedback';
```

Replace the existing `Campaign` interface:

```typescript
export interface Campaign {
  id: string;
  product_id: string;
  campaign_type: CampaignType;
  campaign_name: string | null;
  campaign_objective: string | null;
  engagement_type: EngagementType;
  threshold: number;
  required_hashtags: string[];
  required_mentions: string[];
  required_keywords: string[];
  discount_type: DiscountType;
  discount_value: number;
  discount_description: string | null;
  starts_at: Date;
  ends_at: Date;
  max_redemptions: number | null;
  redemption_count: number;
  pending_behavior: PendingBehavior;
  visibility: CampaignVisibility;
  status: CampaignStatus;
  created_at: Date;
}
```

- [ ] **Step 5: Add `OPENROUTER_API_KEY` to `backend/src/config/index.ts`**

Inside the `schema` object, add after `APIFY_API_TOKEN`:

```typescript
OPENROUTER_API_KEY: z.string().optional().default(''),
```

- [ ] **Step 6: Add `OPENROUTER_API_KEY` to `backend/.env.example`**

Append at the end of the file:

```
# OpenRouter — LLM validation for feedback campaigns (model: deepseek/deepseek-v3-2)
# Get your key at openrouter.ai/keys
OPENROUTER_API_KEY=your-openrouter-api-key
```

- [ ] **Step 7: Type-check**

```bash
cd backend && npm run lint
```

Expected: no errors.

- [ ] **Step 8: Commit**

```bash
git add backend/src/types/index.ts backend/src/config/index.ts backend/.env.example backend/package.json backend/package-lock.json
git commit -m "feat(backend): add PricingTier, SocialLink, FeedbackQuestion types; add OPENROUTER_API_KEY config"
```

Also update the file map entry at the top of the plan:

In the **Backend — modified files** table, change:
`Add OPENROUTER_API_KEY (optional)` — already correct after the edit above.
```

---

### Task 4: Extend productService and products route

**Files:**
- Modify: `backend/src/services/productService.ts`
- Modify: `backend/src/routes/products.ts`

- [ ] **Step 1: Update `createProduct` in `backend/src/services/productService.ts`**

Replace the existing `createProduct` function:

```typescript
export async function createProduct(
  ownerId: string,
  data: {
    name: string;
    url: string;
    description?: string;
    logo_url?: string;
    tagline?: string;
    target_customers?: string;
    problems_solved?: string;
    pricing_tiers?: PricingTier[];
    social_links?: SocialLink[];
    contact_email?: string;
  }
): Promise<Product> {
  const { rows } = await pool.query<Product>(
    `INSERT INTO products
       (owner_id, name, url, description, logo_url,
        tagline, target_customers, problems_solved,
        pricing_tiers, social_links, contact_email)
     VALUES ($1,$2,$3,$4,$5,$6,$7,$8,$9,$10,$11)
     RETURNING *`,
    [
      ownerId,
      data.name,
      data.url,
      data.description ?? null,
      data.logo_url ?? null,
      data.tagline ?? null,
      data.target_customers ?? null,
      data.problems_solved ?? null,
      JSON.stringify(data.pricing_tiers ?? []),
      JSON.stringify(data.social_links ?? []),
      data.contact_email ?? null,
    ]
  );
  return rows[0];
}
```

Add `import type { PricingTier, SocialLink } from '../types';` to the imports at the top of productService.ts (alongside the existing `Product` import).

- [ ] **Step 2: Update `updateProduct` in `backend/src/services/productService.ts`**

Replace the existing `updateProduct` function:

```typescript
export async function updateProduct(
  productId: string,
  ownerId: string,
  data: Partial<{
    name: string;
    url: string;
    description: string;
    logo_url: string;
    tagline: string;
    target_customers: string;
    problems_solved: string;
    pricing_tiers: PricingTier[];
    social_links: SocialLink[];
    contact_email: string;
  }>
): Promise<Product> {
  await getOwnerProduct(productId, ownerId);

  const entries = Object.entries(data).filter(([, v]) => v !== undefined);
  if (!entries.length) throw new AppError(400, 'No fields to update');

  const fields = entries.map(([k], i) => {
    if (k === 'pricing_tiers' || k === 'social_links') return `${k} = $${i + 3}`;
    return `${k} = $${i + 3}`;
  });

  const values = entries.map(([k, v]) =>
    k === 'pricing_tiers' || k === 'social_links' ? JSON.stringify(v) : v
  );

  const { rows } = await pool.query<Product>(
    `UPDATE products SET ${fields.join(', ')} WHERE id = $1 AND owner_id = $2 RETURNING *`,
    [productId, ownerId, ...values]
  );
  return rows[0];
}
```

- [ ] **Step 3: Add `getPublicProduct` to `backend/src/services/productService.ts`**

Add this new function at the end of the file:

```typescript
/** Returns product without contact_email — safe for public API responses */
export async function getPublicProduct(productId: string): Promise<Omit<Product, 'contact_email'> | null> {
  const { rows } = await pool.query<Omit<Product, 'contact_email'>>(
    `SELECT id, owner_id, name, url, description, logo_url,
            tagline, target_customers, problems_solved,
            pricing_tiers, social_links, created_at
     FROM products WHERE id = $1`,
    [productId]
  );
  return rows[0] ?? null;
}
```

- [ ] **Step 4: Update Zod schema in `backend/src/routes/products.ts`**

Replace the existing `productBody` schema:

```typescript
const pricingTierSchema = z.object({
  name: z.string().min(1),
  price: z.string().min(1),
  description: z.string().default(''),
});

const socialLinkSchema = z.object({
  platform: z.string().min(1),
  url: z.string().url(),
});

const productBody = z.object({
  name: z.string().min(1).max(255),
  url: z.string().url(),
  description: z.string().optional(),
  logo_url: z.string().url().optional(),
  tagline: z.string().max(280).optional(),
  target_customers: z.string().optional(),
  problems_solved: z.string().optional(),
  pricing_tiers: z.array(pricingTierSchema).optional(),
  social_links: z.array(socialLinkSchema).optional(),
  contact_email: z.string().email().optional(),
});
```

- [ ] **Step 5: Type-check**

```bash
cd backend && npm run lint
```

Expected: no errors.

- [ ] **Step 6: Commit**

```bash
git add backend/src/services/productService.ts backend/src/routes/products.ts
git commit -m "feat(backend): extend product CRUD with rich SaaS fields"
```

---

## Phase 3: Campaign Service + Routes

### Task 5: Extend campaignService

**Files:**
- Modify: `backend/src/services/campaignService.ts`

- [ ] **Step 1: Update `CreateCampaignData` interface and `createCampaign` function**

Replace the existing `CreateCampaignData` interface and `createCampaign` function:

```typescript
interface CreateCampaignData {
  product_id: string;
  campaign_type: 'x_post' | 'feedback';
  campaign_name?: string;
  campaign_objective?: string;
  engagement_type: EngagementType;
  threshold: number;
  required_hashtags: string[];
  required_mentions: string[];
  required_keywords: string[];
  discount_type: DiscountType;
  discount_value: number;
  discount_description?: string;
  starts_at: string;
  ends_at: string;
  max_redemptions?: number;
  pending_behavior: PendingBehavior;
  visibility: CampaignVisibility;
}

export async function createCampaign(ownerId: string, data: CreateCampaignData): Promise<Campaign> {
  await getOwnerProduct(data.product_id, ownerId);

  const { rows } = await pool.query<Campaign>(
    `INSERT INTO campaigns
       (product_id, campaign_type, campaign_name, campaign_objective,
        engagement_type, threshold, required_hashtags, required_mentions, required_keywords,
        discount_type, discount_value, discount_description,
        starts_at, ends_at, max_redemptions, pending_behavior, visibility)
     VALUES ($1,$2,$3,$4,$5,$6,$7,$8,$9,$10,$11,$12,$13,$14,$15,$16,$17)
     RETURNING *`,
    [
      data.product_id,
      data.campaign_type,
      data.campaign_name ?? null,
      data.campaign_objective ?? null,
      data.engagement_type,
      data.threshold,
      data.required_hashtags,
      data.required_mentions,
      data.required_keywords,
      data.discount_type,
      data.discount_value,
      data.discount_description ?? null,
      data.starts_at,
      data.ends_at,
      data.max_redemptions ?? null,
      data.pending_behavior,
      data.visibility,
    ]
  );
  return rows[0];
}
```

Also add `CampaignType` to the import from `'../types'`:

```typescript
import type { Campaign, CampaignStatus, CampaignType, EngagementType, DiscountType, PendingBehavior, CampaignVisibility } from '../types';
```

- [ ] **Step 2: Add `updateCampaign` function**

Add after `updateCampaignStatus`:

```typescript
export async function updateCampaign(
  campaignId: string,
  ownerId: string,
  data: Partial<Omit<CreateCampaignData, 'product_id'>>
): Promise<Campaign> {
  await getOwnerCampaign(campaignId, ownerId);

  const allowed = [
    'campaign_name', 'campaign_objective', 'engagement_type', 'threshold',
    'required_hashtags', 'required_mentions', 'required_keywords',
    'discount_type', 'discount_value', 'discount_description',
    'starts_at', 'ends_at', 'max_redemptions', 'pending_behavior', 'visibility',
  ];

  const entries = Object.entries(data).filter(([k, v]) => allowed.includes(k) && v !== undefined);
  if (!entries.length) throw new AppError(400, 'No fields to update');

  const fields = entries.map(([k], i) => `${k} = $${i + 3}`);
  const values = entries.map(([, v]) => v);

  const { rows } = await pool.query<Campaign>(
    `UPDATE campaigns SET ${fields.join(', ')} WHERE id = $1 AND product_id IN
       (SELECT id FROM products WHERE owner_id = $2) RETURNING *`,
    [campaignId, ownerId, ...values]
  );
  if (!rows[0]) throw new AppError(404, 'Campaign not found');
  return rows[0];
}
```

- [ ] **Step 3: Add `listProductCampaigns` function**

Add after `listOwnerCampaigns`:

```typescript
export async function listProductCampaigns(productId: string, ownerId: string): Promise<Campaign[]> {
  // Verify owner owns this product
  await getOwnerProduct(productId, ownerId);

  const { rows } = await pool.query<Campaign>(
    `SELECT c.* FROM campaigns c
     WHERE c.product_id = $1
     ORDER BY c.created_at DESC`,
    [productId]
  );
  return rows;
}
```

- [ ] **Step 4: Add `getCampaignCodes` function**

Add after `getCampaignCodeStats`:

```typescript
export interface CampaignCodeRow {
  id: string;
  code: string;
  claimed_by: string | null;
  claimed_at: Date | null;
}

export async function getCampaignCodes(campaignId: string, ownerId: string): Promise<CampaignCodeRow[]> {
  await getOwnerCampaign(campaignId, ownerId);

  const { rows } = await pool.query<CampaignCodeRow>(
    `SELECT id, code, claimed_by, claimed_at
     FROM campaign_codes
     WHERE campaign_id = $1
     ORDER BY created_at ASC`,
    [campaignId]
  );
  return rows;
}
```

- [ ] **Step 5: Add `upsertFeedbackQuestions` and `getFeedbackQuestions` functions**

Add at the end of the file:

```typescript
export interface FeedbackQuestionInput {
  question_type: 'text' | 'mcq' | 'integer';
  question: string;
  options?: string[];
  min_val?: number | null;
  max_val?: number | null;
}

export async function upsertFeedbackQuestions(
  campaignId: string,
  ownerId: string,
  questions: FeedbackQuestionInput[]
): Promise<void> {
  await getOwnerCampaign(campaignId, ownerId);

  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    await client.query('DELETE FROM feedback_questions WHERE campaign_id = $1', [campaignId]);

    for (let i = 0; i < questions.length; i++) {
      const q = questions[i];
      await client.query(
        `INSERT INTO feedback_questions
           (campaign_id, question_type, question, options, min_val, max_val, display_order)
         VALUES ($1,$2,$3,$4,$5,$6,$7)`,
        [
          campaignId,
          q.question_type,
          q.question,
          q.options ?? [],
          q.min_val ?? null,
          q.max_val ?? null,
          i,
        ]
      );
    }
    await client.query('COMMIT');
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
}

export async function getFeedbackQuestions(campaignId: string): Promise<import('../types').FeedbackQuestion[]> {
  const { rows } = await pool.query(
    `SELECT * FROM feedback_questions
     WHERE campaign_id = $1
     ORDER BY display_order ASC`,
    [campaignId]
  );
  return rows;
}
```

- [ ] **Step 6: Type-check**

```bash
cd backend && npm run lint
```

Expected: no errors.

- [ ] **Step 7: Commit**

```bash
git add backend/src/services/campaignService.ts
git commit -m "feat(backend): extend campaign service with new fields, feedback questions, codes listing"
```

---

### Task 6: Extend campaigns route

**Files:**
- Modify: `backend/src/routes/campaigns.ts`

- [ ] **Step 1: Update the Zod `campaignSchema` in `backend/src/routes/campaigns.ts`**

Replace the existing `campaignSchema`:

```typescript
const campaignSchema = z.object({
  product_id: z.string().uuid(),
  campaign_type: z.enum(['x_post', 'feedback']).default('x_post'),
  campaign_name: z.string().min(1).max(255).optional(),
  campaign_objective: z.string().optional(),
  engagement_type: z.enum(['likes', 'retweets', 'replies', 'quotes']).default('likes'),
  threshold: z.number().int().positive().default(1),
  required_hashtags: z.array(z.string()).default([]),
  required_mentions: z.array(z.string()).default([]),
  required_keywords: z.array(z.string()).default([]),
  discount_type: z.enum(['percentage', 'flat', 'free_trial']),
  discount_value: z.number().positive(),
  discount_description: z.string().optional(),
  starts_at: z.string().datetime(),
  ends_at: z.string().datetime(),
  max_redemptions: z.number().int().positive().optional(),
  pending_behavior: z.enum(['HOLD', 'REJECT']).default('HOLD'),
  visibility: z.enum(['PUBLIC', 'UNLISTED']).default('PUBLIC'),
});
```

- [ ] **Step 2: Add imports for new service functions**

At the top of `backend/src/routes/campaigns.ts`, extend the import from `campaignService`:

```typescript
import {
  createCampaign,
  listOwnerCampaigns,
  listProductCampaigns,
  getOwnerCampaign,
  updateCampaign,
  updateCampaignStatus,
  uploadCampaignCodes,
  addManualCodes,
  getCampaignCodeStats,
  getCampaignCodes,
  upsertFeedbackQuestions,
  getFeedbackQuestions,
} from '../services/campaignService';
```

- [ ] **Step 3: Add `PUT /:id` (full campaign update) before the existing `PATCH /:id/status` handler**

```typescript
router.put('/:id', async (req, res, next) => {
  try {
    const data = campaignSchema.omit({ product_id: true }).partial().parse(req.body);
    const campaign = await updateCampaign(req.params.id, req.owner!.id, data as any);
    res.json(campaign);
  } catch (err) {
    if (err instanceof z.ZodError) return next(new AppError(400, err.errors[0].message));
    next(err);
  }
});
```

- [ ] **Step 4: Add `GET /product/:productId` (list campaigns by product)**

Add after the existing `GET /` handler:

```typescript
router.get('/product/:productId', async (req, res, next) => {
  try {
    const campaigns = await listProductCampaigns(req.params.productId, req.owner!.id);
    res.json(campaigns);
  } catch (err) {
    next(err);
  }
});
```

- [ ] **Step 5: Add `GET /:id/codes` (list codes with status)**

Add after the existing `POST /:id/codes` handler:

```typescript
router.get('/:id/codes', async (req, res, next) => {
  try {
    const codes = await getCampaignCodes(req.params.id, req.owner!.id);
    const stats = await getCampaignCodeStats(req.params.id);
    res.json({ codes, stats });
  } catch (err) {
    next(err);
  }
});
```

- [ ] **Step 6: Add `GET /:id/questions` and `PUT /:id/questions` handlers**

Add after the `GET /:id/codes` handler:

```typescript
const questionInputSchema = z.object({
  question_type: z.enum(['text', 'mcq', 'integer']),
  question: z.string().min(1),
  options: z.array(z.string()).optional(),
  min_val: z.number().int().optional().nullable(),
  max_val: z.number().int().optional().nullable(),
});

router.get('/:id/questions', async (req, res, next) => {
  try {
    await getOwnerCampaign(req.params.id, req.owner!.id); // ownership check
    const questions = await getFeedbackQuestions(req.params.id);
    res.json(questions);
  } catch (err) {
    next(err);
  }
});

router.put('/:id/questions', async (req, res, next) => {
  try {
    const { questions } = z
      .object({ questions: z.array(questionInputSchema) })
      .parse(req.body);
    await upsertFeedbackQuestions(req.params.id, req.owner!.id, questions);
    res.json({ message: 'Questions updated' });
  } catch (err) {
    if (err instanceof z.ZodError) return next(new AppError(400, err.errors[0].message));
    next(err);
  }
});
```

- [ ] **Step 7: Type-check**

```bash
cd backend && npm run lint
```

Expected: no errors.

- [ ] **Step 8: Commit**

```bash
git add backend/src/routes/campaigns.ts
git commit -m "feat(backend): add PUT /:id, GET /product/:id, GET+PUT /:id/questions, GET /:id/codes routes"
```
