# HavePerks — Frontend Design System

## Overview

The frontend has **three distinct design layers** that serve different contexts. Understanding which layer applies where is critical before building any internal page.

---

## Layer 1: The Juice Landing (JuiceHome)

The homepage. Fully implemented. This is the brand's public face.

### Color Palette

All colors are CSS variables and Tailwind tokens defined in `tailwind.config.js` and `index.css`.

| Token | Value | Usage |
|---|---|---|
| `brand-black` | `rgb(29 28 27)` | Default text, dark backgrounds |
| `brand-bone` | `rgb(255 255 235)` | Off-white/cream, primary light bg |
| `brand-green` | `rgb(94 168 94)` | Hero / default body bg |
| `brand-peach` | `rgb(255 186 180)` | Section background, text selection |
| `brand-light-blue` | `rgb(182 222 219)` | Section background |
| `brand-yellow` | `rgb(247 247 128)` | Custom cursor, nav hover accent |
| `brand-gray` | `rgb(216 219 198)` | Buttons, neutral fills |
| `brand-sand` | `rgb(207 164 108)` | Secondary accent |
| `brand-orange` | `rgb(255 131 86)` | Tertiary accent |
| `brand-off-white` | `rgb(249 249 243)` | Loader text, near-white |
| `#FEFD99` | (no token) | `bg-brand-yellow-perks` — "For SaaS Owners" section bg |

**The body background color changes per section.** Each section declares `data-bg-color="bg-brand-*"`. The `useBgColorSwitcher` hook watches scroll position and transitions the body class — producing a slow 0.5s color fade as sections enter the viewport.

Per-body-class the text color also changes:
- `bg-brand-green` → text `#1d1c1b`
- `bg-brand-peach` → text `#7c4563`
- `bg-brand-light-blue` → text `#206ad1`
- `bg-brand-bone` → text `#1d1c1b`
- `bg-brand-black` → text `#ffffeb`

The header uses `mix-blend-difference` with `color: var(--bg-color)` so the logo and hamburger lines always invert against the current background automatically.

### Typography

| Name | Font | Weight | Size | Notes |
|---|---|---|---|---|
| Display (heading) | **Riposte** | 400 (regular) | h1–h6 scale | All headings; light weight only |
| Mono / UI labels | **Juice Mono** | 400 | 0.75rem | Eyebrows, dates, metadata, code |
| Hero wordmark | **REM** | 900 | 15vw | "HAVE PERKS" letterform only |
| Footer wordmark | **Fraunces** | 900 italic | clamp(3rem, 10vw, 8rem) | "haveperks" in footer CTA |

**Type scale** (Riposte, all weight 400, line-height tight):
- `h1` / `.text-h1` — 3.5rem (mobile: 2.5rem)
- `h2` / `.text-h2` — 3rem (mobile: 2.25rem)
- `h3` / `.text-h3` — 2.5rem (mobile: 2rem)
- `h4` / `.text-h4` — 2rem (mobile: 1.5rem)
- `h5` / `.text-h5` — 1.5rem (mobile: 1.25rem)
- `h6` / `.text-h6` — 1.25rem
- `p` — 1.13rem, weight 300
- `.text-eyebrow` — 0.75rem, Juice Mono, uppercase, `letter-spacing: 0.05em`, `margin-bottom: 1.5rem`

The base font-size is fluid: `calc(0.625rem + 0.41666vw)` at large viewports, locked to `16px` on mobile.

### Spacing

Section padding uses custom utilities:
- `.py-section-sm` — 4rem top/bottom (mobile: 3rem)
- `.py-section-md` — 9rem top/bottom (mobile: 4rem)
- `.py-section-lg` — 10rem top/bottom (mobile: 4rem)
- `.py-section-xl` — 14rem top/bottom (mobile: 7rem)

Grid is always 12-column, `gap-6`. Padding is `px-8` desktop, `px-4` mobile.

### Section Structure & Sections

Every section uses `data-snap-section` for the scroll snap system and `data-bg-color` for the background switcher.

| Section | Background | Key elements |
|---|---|---|
| **Hero** | `brand-green` | "HAVE PERKS" wordmark at 15vw, h1 subtitle uppercase, mono bottom bar with X handle + campaign count, fixed basketball + hand animation |
| **About** | `brand-bone` | Centered AnimatedText headline, 4-col/8-col grid, VideoPlayer, mono "How it works" link with arrow |
| **Work** | (inherits, switches to `brand-black` on headline) | Staggered 2-col cards with CardReveal, SlotMachine icons, VideoPlayer, uppercase h3 titles, "Start exploring" button |
| **Capabilities** | (switching) | Eyebrow "FOR SAAS OWNERS", AnimatedText h2 uppercase, 3-col services list numbered `01/02/03`, small logo SVGs |
| **Latest** | (switching to `brand-bone`) | "Live Campaigns" h1, blog-post list with colored category tags, border-separated rows, date + number columns |
| **Footer** | `brand-black` | Fraunces italic wordmark, h4 tagline, yellow CTA button, 3-column nav links, mono bottom bar |

### Interactive Components

**Custom cursor** (`CustomCursor.tsx`): Yellow pill (`#f7f780`) that appears on `[data-custom-cursor]` elements showing a label (e.g. "spin the ball", "see step"). Tracks pointer with GSAP `0.2s` lag. Disappears by default.

**Loader** (`Loader.tsx`): Full-screen `brand-black` overlay. Plays through 10 SVG frames at 0.125s intervals, counts up to ~193%, then slides up via GSAP power3.inOut. Shown once per session (sessionStorage flag).

**SlotMachine** (`SlotMachine.tsx`): 3-column grid of brain/heart/star SVG icons. On scroll-enter they animate downward (circ.in then circ.out) with staggered column delays. 32×32px each, `gap: 16px`.

**AnimatedText** (`AnimatedText.tsx`): Wraps text in word spans, reveals each word with `translateY(16px) → 0` stagger via GSAP on scroll entry. Initial opacity 0.

**CardReveal** (`CardReveal.tsx`): Wraps content with `opacity: 0; transform: translateY(25%)` revealed on scroll via GSAP.

**SectionDots / SectionNavButtons**: Right-edge navigation dots + up/down arrows for the scroll-snap sections. Always visible when sections are present.

**Lenis smooth scroll** + **ScrollTrigger** throughout for parallax (ball in hero, card reveals, text stagger).

### UI Patterns (Juice)

**Links** use `.link-underline` — a `::after` pseudo-element full-width line that retracts to 0 on hover. Arrow icons use `.arrow-icon` class that translates `+2px` on `a:hover`.

**Buttons** in the Juice layer are raw `<a>` tags styled inline:
- Outline: `border border-brand-black text-brand-black hover:bg-brand-black hover:text-brand-bone`
- Filled gray: `bg-brand-gray text-brand-black border border-brand-black hover:bg-transparent`
- Yellow outline (footer): `border border-brand-yellow text-brand-yellow hover:bg-brand-yellow hover:text-brand-black`
- All: `font-mono text-[0.88rem] uppercase leading-none py-3 px-4 rounded-sm inline-flex items-center`

**Header banner** tags have context-aware bg colors that flip automatically with the body class (see CSS `.header-banner` rules).

**Slide menu**: Full-height `brand-black` drawer, max-width `31.5rem`, slides in from the right. h1-sized uppercase nav links, `font-mono uppercase text-xs` social links at bottom.

---

## Layer 2: The Marketplace Scroll Experience

The `/` route currently. A standalone immersive experience — dark, cinematic, no nav.

### Design Language

Completely separate from the Juice layer. Does not use Tailwind classes — styled entirely with inline style objects.

| Element | Value |
|---|---|
| Background | `#2a1005` (dark soil brown) |
| Text / accent | `#ede8da` (warm cream) |
| Halftone texture | `radial-gradient` dot pattern `rgba(237,232,218,0.07)` at 22px grid |
| Headline font | **Oswald**, 700, uppercase, `letter-spacing: 0.05em`, `clamp(1.3rem, 2.6vw, 3rem)` |
| Logo font | **Fraunces**, 900 italic, `1.3rem` |
| Nav/label font | **Onest**, 600 |
| CTA button | Cream bg `#ede8da`, dark text `#2a1005`, pill shape `border-radius: 999px`, Fraunces italic |

**The mechanic:** Scroll locks the page. Each scroll gesture plays one of 4 video segments (0–1.5s, 1.5–3s, 3–5s, 5–8s) from `mainmarket.mov`. Reverse scroll plays backward with rAF scrubbing. Copy slides in from the right / out to the left between segments. Progress dots on the right edge. The "Get In →" CTA only reveals after all 4 segments complete.

---

## Layer 3: Inner Pages (Auth, Dashboard, Campaigns)

The authenticated/functional pages. Currently uses a **dark violet/gold theme** with custom utility class names that do NOT exist yet in the CSS. These need to be defined before the inner pages render correctly.

### Missing CSS Classes (need implementation)

The inner pages reference these custom classes throughout:
- **Backgrounds**: `bg-bg-mid`, `bg-bg-violet`
- **Glass surface**: `glass` (frosted/translucent card)
- **Surface**: `surface`
- **Typography**: `font-display`, `text-star-white`, `text-lavender`, `text-gold`, `text-text-muted`, `label-overline`
- **Form**: `field-base`, `field-error`
- **Button variants**: `btn-gold`, `btn-ghost-light`, `btn-outline-rose`, `btn-danger`, `btn-sm`, `btn-md`, `btn-lg`
- **Layout**: `rule` (horizontal divider), `reveal` (scroll reveal), `delay-100`, `delay-200`, `delay-300`
- **State**: `skeleton` (loading placeholder)

### Current Inner Page Color Intent

Based on usage in the code:
| Token | Intended Color |
|---|---|
| `bg-bg-mid` | Dark background (main page bg) |
| `bg-bg-violet` | Slightly lighter violet-dark (card/section bg) |
| `text-star-white` | Bright near-white (primary headings) |
| `text-gold` | Gold accent (CTA labels, approved state, links) |
| `text-lavender` | Muted purple (metadata, mono labels) |
| `text-text-muted` | Low-contrast gray (body copy, secondary) |
| `glass` | Semi-transparent frosted card with lavender/15 border |

### Inner Page Typography Intent

| Class | Usage |
|---|---|
| `font-display font-black` | Headlines, product names, large numbers |
| `font-mono` | Labels, dates, metadata, codes, overlines |
| `label-overline` | Section labels (small uppercase, gold or muted) |
| `text-3xl`, `text-4xl`, `text-2xl` | Headline sizes |
| `text-sm`, `text-xs` | Body text and metadata |

### Inner Page Patterns

**Campaign Detail** (`CampaignDetail.tsx`):
- Product logo in 56px rounded square or initial-letter gold fallback
- Discount hero: massive gold number (`clamp(4rem, 12vw, 9rem)`) + white unit label
- Steps list: numbered `01` `02`... with lavender border separators
- Claim section: contained `bg-bg-violet` card with rounded corners

**Dashboard** (`Dashboard.tsx`):
- `label-overline` section headers
- `glass` cards for campaign rows and claim items
- `skeleton` loading placeholders (animated shimmer)
- Accordion for "My post claims" section
- Badge system: `gold` = active/approved, `lavender` = ended/paused/expired, `rose` = rejected

**Login** (`Login.tsx`):
- Centered single-column, `max-w-sm`
- `MarketMoney` wordmark with gold accent on "Money"
- `rule` horizontal divider
- `surface` card for the "link sent" state

---

## Design Principles

1. **Color is motion.** The landing page is animated through color — the bg switches as you scroll. Internal pages should keep the dark-ground feeling but add warmth with gold accents, not more background switching.

2. **Typography carries hierarchy.** Riposte at weight 400 for headings (Juice), `font-display font-black` for dashboard headlines. Never use bold Riposte — it's too heavy. The weight contrast between 300 body and 400 headings IS the hierarchy.

3. **Mono for data, sans for story.** Juice Mono / `font-mono` is reserved for: numbers, dates, codes, labels, metadata, tags. Never use it for body paragraphs or calls to action.

4. **Uppercase for structure.** UPPERCASE text indicates either: a section label/eyebrow, a button/CTA, a nav item, or an h3+ heading in the Juice layer. Never uppercase body copy.

5. **Organic roundness, not corporate roundness.** Radius is `rounded-sm` (2–4px) throughout the Juice layer. Not `rounded-xl`, not `rounded-full` except for pill CTAs in the Marketplace experience. Keep it close to square.

6. **Restraint on color.** At any one moment, maximum 2 brand colors are visible. The hero is green + bone. The footer is black + yellow. Inner pages are dark bg + one accent (gold). Never mix all brand colors on one page.

---

## Animations & Motion

| System | Library | Usage |
|---|---|---|
| Smooth scroll | **Lenis** v1.3+ | All pages using `useLenis` hook |
| Scroll triggers | **GSAP ScrollTrigger** | Card reveals, parallax, text stagger |
| UI transitions | **GSAP** | Loader, slide menu, cursor, header scroll hide |
| CSS transitions | Tailwind / inline | Body bg color (0.5s ease), link underlines (0.3s), arrow (0.3s), image hover scale (0.45s → 0.3s cubic) |
| Scroll snap | Custom (`useScrollSnap`) | Section-level snap on JuiceHome |

**Standard reveal pattern:**
```
gsap.set(el, { opacity: 0, y: 25 })
ScrollTrigger.create({ trigger: el, start: 'top 80%', onEnter: () =>
  gsap.to(el, { opacity: 1, y: 0, duration: 0.7, ease: 'circ.out' })
})
```

**Animated text pattern:**
- Words split, each word gets `opacity: 0; transform: translateY(16px)`
- GSAP stagger reveal from `[data-animated-text]` on scroll entry

---

## File Map

```
frontend/src/
├── index.css                    ← all base CSS, CSS variables, body bg states, component CSS
├── tailwind.config.js           ← color tokens, font stack, type scale, spacing, z-index
├── components/
│   ├── juice/                   ← landing page components (Layer 1)
│   │   ├── Header.tsx           ← mix-blend nav, slide menu
│   │   ├── Hero.tsx             ← ball + hand parallax
│   │   ├── AboutSection.tsx     ← brand-bone bg, video + text
│   │   ├── WorkSection.tsx      ← brand-black section, card reveals, slot machine
│   │   ├── CapabilitiesSection.tsx ← for SaaS owners, 3-col services
│   │   ├── LatestSection.tsx    ← live campaigns list
│   │   ├── Footer.tsx           ← brand-black, Fraunces wordmark
│   │   ├── Loader.tsx           ← frame animation + slide-up exit
│   │   ├── CustomCursor.tsx     ← yellow pill cursor
│   │   ├── AnimatedText.tsx     ← word-by-word reveal
│   │   ├── CardReveal.tsx       ← translateY reveal on scroll
│   │   ├── SlotMachine.tsx      ← icon columns animation
│   │   ├── VideoPlayer.tsx      ← muted autoplay video
│   │   ├── SectionDots.tsx      ← right-edge progress dots
│   │   └── SectionNavButtons.tsx ← up/down nav
│   └── ui/                      ← inner page primitives (Layer 3)
│       ├── Button.tsx           ← variants: gold, ghost-light, outline-rose, danger
│       ├── Badge.tsx            ← variants: gold, rose, lavender
│       ├── Card.tsx             ← glass or standard card
│       └── Input.tsx            ← field-base / field-error
├── hooks/
│   ├── useLenis.ts              ← Lenis smooth scroll init
│   ├── useBgColorSwitcher.ts    ← body class bg switching
│   ├── useAnimatedText.ts       ← GSAP word reveal
│   └── useScrollSnap.ts        ← section snap + index tracking
└── pages/
    ├── JuiceHome.tsx            ← Layer 1: landing
    ├── Marketplace.tsx          ← Layer 2: scroll video experience
    ├── CampaignDetail.tsx       ← Layer 3: dark/gold
    ├── Dashboard.tsx            ← Layer 3: dark/gold
    ├── Login.tsx                ← Layer 3: dark/gold
    ├── ProductNew.tsx           ← Layer 3: dark/gold
    ├── CampaignNew.tsx          ← Layer 3: dark/gold
    └── CampaignManage.tsx       ← Layer 3: dark/gold
```

---

## Open Questions for Internal Pages

Before building the inner pages, decisions needed:

1. **Should inner pages use the Juice color system** (brand-green / brand-bone backgrounds) or keep the current dark violet/gold direction? The `.impeccable.md` explicitly calls the dark violet/gold a "separate context."

2. **Which fonts apply to inner pages?** Currently the code references `font-display` (not Riposte). Is this Fraunces? Riposte? Something else?

3. **Where does the CSS for `bg-bg-mid`, `glass`, `btn-gold` etc. live?** These need to be added to `index.css` as `@layer components` rules or as Tailwind tokens before any inner page renders correctly.
