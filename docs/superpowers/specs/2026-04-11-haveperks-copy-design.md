# haveperks — Landing Page Copy Design

**Date:** 2026-04-11
**Scope:** Replace all Juice agency template text with haveperks brand copy across `frontend/src/components/juice/` components and `frontend/src/pages/JuiceHome.tsx`.
**Copy voice:** Minimal/punchy uppercase headings (matches template design language) + warm body copy (user-facing, approachable).
**Images:** Placeholder images remain as-is; will be replaced by owner separately.

---

## 1. Header (`Header.tsx`)

**Announcement banner:** Remove entirely — the `header-banner-wrapper` div and its `<a>` tag are deleted.

**Slide menu nav links:**
> Home · How It Works · Browse Campaigns · For Owners · Sign In

**Social links (slide menu footer):**
> Twitter (X) · Instagram · LinkedIn
> *(URLs updated to haveperks handles — use `#` as placeholder until real handles are confirmed)*

---

## 2. Hero (`Hero.tsx`)

**Wordmark:** Replace the large JUICE SVG (`JuiceWordmark` component) with a plain styled text element rendering **"haveperks"** in the same Fraunces/Oswald font family used elsewhere.

**Tagline (h1, two lines):**
> Line 1: "Discover SaaS tools that are worth talking about."
> Line 2: "Share them on X. Earn real perks."

**Mono descriptor (top-right grid cell):**
> "Perks for people who love great software"

**Bottom-left mono (replaces PHONE):**
> "X (TWITTER) : @haveperks"

**Bottom-right mono (replaces ORLANDO clock):**
> "LIVE CAMPAIGNS : 24"
> *(Static value for now; clock removed)*

---

## 3. About Section (`AboutSection.tsx`)

**Animated quote (large centered `AnimatedText`):**
> "We connect curious people to SaaS tools they'll love — and reward them for spreading the word."

**Body paragraph:**
> "haveperks is where software discovery meets real rewards. Browse campaigns from SaaS founders, share your honest take on X, and when your post hits its engagement goal — a unique discount code is yours."

**CTA link text:** "How it works →"
*(href remains `/about` for now)*

---

## 4. Work Section (`WorkSection.tsx`)

**Section heading (h2):**
> "Here's how it works. Simple, rewarding, and built for you."

**5 step cards** — titles only; image `src` and `alt` values updated to match steps, actual images to be supplied later:

| Card | New Title | New `alt` |
|---|---|---|
| 1 (was Upwork Cookbook) | "Browse the Marketplace" | "Browse the haveperks marketplace" |
| 2 (was Formula 1 Las Vegas) | "Find a Campaign You Like" | "Find a SaaS campaign on haveperks" |
| 3 (was Raised) | "Connect Your X Account" | "Connect your X account to haveperks" |
| 4 (was Harpie) | "Post & Hit Your Engagement Goal" | "Post on X and hit your engagement goal" |
| 5 (was Nauwork) | "Claim Your Perk" | "Claim your perk on haveperks" |

**`data-custom-cursor-text`** on each card: change from `"view project"` → `"see step"`

**Bottom CTA button:** "Start exploring →"
*(href: `/marketplace` or `/` depending on routing)*

---

## 5. Capabilities Section (`CapabilitiesSection.tsx`)

**Eyebrow (`h2`):** `FOR SAAS OWNERS`

**Heading (`AnimatedText h3`):**
> "Everything you need to turn users into your best marketers."

**Video:** Keep as-is for now.

**Column 01 — heading:** `Register Your SaaS`
List items:
- List Your Product
- Set Discount Type
- Define Eligibility Rules
- Instant Activation
- Free to List

**Column 02 — heading:** `Launch a Campaign`
List items:
- Set Engagement Goal
- Choose Metric (Likes / Retweets / Replies)
- Upload Coupon Codes via CSV
- Set Campaign Duration
- Auto-Pause When Codes Run Out

**Column 03 — heading:** `Watch It Spread`
List items:
- Live Redemption Tracking
- Viral Reach Dashboard
- Owner Email Alerts
- Pause or Resume Anytime
- Analytics per Campaign

*The three `JuiceSmallLogo` instances remain as decorative icons for now.*

---

## 6. Latest Section (`LatestSection.tsx`)

**Section heading (`h2`):** "Live Campaigns"

**CTA button:** "Browse all campaigns →"
*(href: `/marketplace`)*

**3 filler campaign rows** (replace the `POSTS` array):

```ts
const POSTS = [
  {
    title: 'Draftly — 30% Off for Users Who Share',
    date: 'Apr 2026',
    category: 'Writing Tools',
    href: '/marketplace',
    color: 'var(--brand-yellow)',
  },
  {
    title: 'Taskflow Pro — Free 3-Month Trial via X Post',
    date: 'Mar 2026',
    category: 'Productivity',
    href: '/marketplace',
    color: 'var(--brand-light-blue)',
  },
  {
    title: 'ShipFast — $50 Off for Developers Who Spread the Word',
    date: 'Feb 2026',
    category: 'Dev Tools',
    href: '/marketplace',
    color: 'var(--brand-peach)',
  },
];
```

---

## 7. Footer (`Footer.tsx`)

**Large wordmark:** Replace the `FooterWordmark` SVG with a styled text element rendering **"haveperks"** — large, matching the footer's cream-on-black color scheme.

**Tagline (`h3`):**
> "Discover tools you love. Earn perks you deserve."

**CTA button text:** "Start exploring"
*(href: `/marketplace`)*

**NAVIGATE links:**
> Homepage · How It Works · Browse Campaigns · For Owners · Sign In

**SOCIAL & STUFF links:**
> Twitter (X) · Instagram · LinkedIn
> *(hrefs: `#` until real handles confirmed)*

**CONTACT DEETS:**
> hello@haveperks.com

**Bottom bar — left:** `© 2026 HAVEPERKS. · PRIVACY POLICY`

**Bottom bar — right (replaces "WE'RE GRITTY AF" + location line):**
> "PERKS FOR REAL HUMANS."
> "BUILT FOR THE SAAS GENERATION."

---

## Out of Scope

- Image/video asset replacement (owner will supply separately)
- Routing — hrefs use existing routes or `#` as placeholder
- The `Loader.tsx` "Loading X%" text — no change needed
- The `CustomCursor.tsx` — no text content
- Backend or auth pages — not touched in this spec
