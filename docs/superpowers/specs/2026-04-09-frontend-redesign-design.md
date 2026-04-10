# Frontend Redesign — Design Spec
**Date:** 2026-04-09  
**Status:** Approved

---

## Overview

Full remake of the MarketMoney frontend. The landing page (Marketplace) becomes a cinematic, scroll-driven storytelling experience. All other pages adopt the new color palette and design language. No existing frontend files are reused — this is a ground-up rebuild using the same React + TypeScript + Vite + TailwindCSS stack.

---

## Color Palette (extracted from aa.png)

| Token | Hex | Usage |
|---|---|---|
| `--bg-deep` | `#0e0b22` | Page background, navbar base |
| `--bg-mid` | `#1e1840` | Cards, surfaces, footer |
| `--bg-violet` | `#2e2468` | Secondary surfaces |
| `--violet` | `#3a2878` | Gradient mid-point |
| `--lavender` | `#9080c8` | Muted text, labels, borders |
| `--rose` | `#c87898` | Accent, chapter labels, badges |
| `--gold` | `#f0c040` | Primary CTA, logo accent, progress bar |
| `--star-white` | `#e8f0ff` | Primary body text, headings |
| `--text-muted` | `#c8b8e8` | Secondary body text |
| `--earth` | `#4a5c38` | Gradient end (ground in story) |

---

## Landing Page (Marketplace) — Scroll-Driven Storytelling

### Video Background
- `v1.mp4` and `v2.mp4` placed at `/public/v1.mp4` and `/public/v2.mp4`
- Two `<video>` elements, both `preload="auto"` `muted` `playsInline` `loop={false}`
- Video covers 100% of viewport width and height (`object-fit: cover`, `position: fixed`)
- **Never** autoplay — only `currentTime` is manipulated
- `v1` is active for the first half of the scroll track, `v2` for the second half
- On scroll up, `currentTime` decreases naturally (full reversibility)

### Inward Gradient Mask
Applied over the video via an absolutely positioned `<div>`:
```css
background: radial-gradient(
  ellipse 85% 85% at 50% 40%,
  transparent 20%,
  rgba(14,11,34,0.45) 70%,
  rgba(14,11,34,0.80) 100%
);
```
Additional feather gradients at top (60px) and bottom (120px) fade into `--bg-deep`.

### Scroll Architecture
- A tall scroll container: `height: 350vh` (the "scroll track")
- Video and overlays are `position: fixed; inset: 0` — they don't scroll, the track does
- Scroll progress: `progress = scrollY / (scrollHeight - innerHeight)` → clamped 0–1
- v1 plays for `progress` 0–0.5, v2 plays for 0.5–1.0
- After the scroll track ends, `position: fixed` releases and the campaigns section scrolls normally

### Story Chapters (overlaid on video, centered)
Three chapters, each occupying ~1/3 of the scroll track. Chapter text fades in when entering its scroll range and fades out when leaving.

| # | Progress | Label | Headline | Body |
|---|---|---|---|---|
| 1 | 0–0.33 | Chapter 1 · The Seed | "A SaaS is *planted.*" | A founder builds something real. Nobody knows it exists — yet. |
| 2 | 0.33–0.66 | Chapter 2 · The Gathering | "People *discover* it." | Users like you find it. They believe in it. They want to tell the world. |
| 3 | 0.66–1.0 | Chapter 3 · The Water | "They post. It *grows.*" | Share on X. Hit the engagement goal. Earn a real discount — automatically. |

Chapter text sits centered, upper ~60% of viewport. Fade controlled by `opacity` transition driven by scroll progress.

CTAs appear in Chapter 3: gold "Browse campaigns →" + ghost "Sign in".

### Floating Social Icons
6–8 small frosted-glass pills (♥ count, ↻ count, 💬 count) scattered in the middle area of the viewport. They gently drift using CSS keyframe animations (subtle, not distracting).

### Thin Gold Progress Bar
2px bar just below the navbar, width = `progress * 100%`. Color: gold → rose gradient.

### Video Progress Bar
Below the navbar, 2px height, shows combined video playback progress.

### Campaigns Section (glass cards, on frozen video)
- After the scroll track ends, the fixed video is replaced by a static frozen frame (video stays visible under the campaigns section via `position: absolute`)
- Campaign cards: `backdrop-filter: blur(14px)`, `background: rgba(14,11,34,0.70)`, `border: 1px solid rgba(144,128,200,0.16)`
- Section header: rose label "Live campaigns", lavender count
- Each row: product name + sub-label | discount badge (gold or rose) | "Claim →" button
- Loading skeleton uses lavender shimmer

### Navbar
- `position: sticky; top: 0; z-index: 50`
- `background: rgba(14,11,34,0.30); backdrop-filter: blur(16px)`
- Border bottom: `1px solid rgba(255,255,255,0.05)`
- Logo: `Market` (star-white) + `Money` (gold)
- Right: nav links (lavender) + gold pill CTA

### Footer
- Solid `--bg-mid` (`#1e1840`) — the only non-video section
- Logo, nav links, copyright

---

## Other Pages

All other pages (`/campaign/:id`, `/login`, `/verify`, `/auth/callback`, `/dashboard`, `/products/new`, `/campaigns/new`, `/campaigns/:id`) adopt the new palette but use a standard solid `--bg-deep` background with no video. The same navbar and footer apply.

---

## Technical Architecture

### File Structure (frontend/src)
```
api/                  — unchanged (typed fetch wrappers)
contexts/             — unchanged (auth)
types/                — unchanged
components/
  ui/                 — Button, Input, Badge, Card rebuilt with new tokens
  layout/
    Navbar.tsx        — rebuilt, transparent/glass
    Footer.tsx        — new, minimal solid
  ScrollVideo.tsx     — scroll-driven dual-video controller
  StoryChapter.tsx    — fade-in/out chapter text overlay
  FloatingIcons.tsx   — drifting social icon pills
  CampaignCard.tsx    — rebuilt as glass row
pages/
  Marketplace.tsx     — full rebuild (scroll story + campaigns)
  CampaignDetail.tsx  — palette update
  Login.tsx           — palette update
  Dashboard.tsx       — palette update
  ... (other pages)   — palette update
index.css             — new color tokens, new utility classes
```

### ScrollVideo Component Contract
```tsx
// Mounts two <video> elements (hidden, preloaded)
// Exposes progress (0–1) via a scroll event listener
// Sets video.currentTime based on progress
// Renders fixed full-viewport container with inward mask overlay
// Children rendered as overlay (chapters, navbar, etc.)
```

### Tailwind Config
Add custom colors mapping to CSS variables: `bg-deep`, `bg-mid`, `bg-violet`, `lavender`, `rose-accent`, `gold`, `star-white`, `text-muted`, `earth`.

---

## Constraints
- Videos must be served from `/public/` — no CDN assumed
- `preload="auto"` may cause slow initial load on mobile; acceptable for now
- `backdrop-filter` requires `-webkit-` prefix for Safari
- `currentTime` scrubbing works best with MP4 (H.264) — confirmed format
- No impressions metric (X Basic API limitation) — engagement = likes, retweets, replies only

---

## Out of Scope
- Mobile-specific video handling (reduced motion, autoplay restrictions)
- Video compression/optimization pipeline
- Additional story chapters (story not fully written yet)
- SaaS owner landing page / separate marketing page
