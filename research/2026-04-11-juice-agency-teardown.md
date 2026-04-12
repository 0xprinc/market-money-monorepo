# Site Teardown: Juice Agency

**URL:** https://www.juice.agency  
**Built by:** Juice Agency (in-house)  
**Platform:** Astro v5.2.5 (SSG)  
**Date analyzed:** 2026-04-11

---

## Tech Stack (Confirmed from Source)

| Technology | Evidence | Purpose |
|---|---|---|
| Astro v5.2.5 | `<meta name="generator" content="Astro v5.2.5">` | Static site generator |
| React | `astro-island` component hydration | Rive animation component |
| GSAP | `gsap-core.DVkb49Oy.js`, ScrollTrigger imports | Animations, scroll effects, timeline |
| GSAP ScrollTrigger | `ScrollTrigger.CpFktyOr.js` | Scroll-triggered animations |
| Lenis | `Layout.astro` JS, window.lenis | Smooth scrolling |
| Rive | `RiveAnimation.C95C2ldz.js` | Interactive spinning ball |
| TailwindCSS | Utility classes throughout HTML | Styling |
| Partytown | Inline script in head | Off-thread Google Tag Manager |

---

## Design System

### Colors (CSS Custom Properties)

| Name | Value | Usage |
|---|---|---|
| `--brand-green` | `rgb(94 168 94)` / `#5ea85e` | Default body background |
| `--brand-bone` | `rgb(255 255 235)` / `#ffffeb` | Light sections, body text on dark |
| `--brand-black` | `rgb(29 28 27)` / `#1d1c1b` | Dark sections, text |
| `--brand-yellow` | `rgb(247 247 128)` / `#f7f780` | Custom cursor, CTA hover, links |
| `--brand-peach` | `rgb(255 186 180)` / `#ffbab4` | Selection color, tags |
| `--brand-orange` | `rgb(255 131 86)` | Tags |
| `--brand-sand` | `rgb(207 164 108)` | Tags |
| `--brand-gray` | `rgb(216 219 198)` | Buttons |
| `--brand-light-blue` | `rgb(182 222 219)` / `#b6dedb` | Header banner on green sections |
| `--brand-off-white` | `rgb(249 249 243)` | Loader text |
| `--brand-blue` | `rgb(32 106 209)` | Text on light-blue bg |

**Body background transitions** — driven by IntersectionObserver + `data-bg-color` attributes:
```css
body { transition: background-color 0.5s ease-in-out, color 0.5s ease-in-out; }
body.bg-brand-green  { background: #5ea85e; color: #1d1c1b; }
body.bg-brand-bone   { background: #ffffeb; color: #1d1c1b; }
body.bg-brand-black  { background: #1d1c1b; color: #ffffeb; }
body.bg-brand-peach  { background: #ffbab4; color: #7c4563; }
body.bg-brand-light-blue { background: #b6dedb; color: #206ad1; }
```

### Typography

| Role | Font | Weight | Size |
|---|---|---|---|
| Body/headings | `Riposte` (custom) | 300, 400 | Via rem scale |
| Monospace / overlines | `Juice Mono` (custom) | 400 | 0.75rem |

**Font files (local):**
- `/fonts/Riposte-Light.woff2` — weight 300
- `/fonts/Riposte-Regular.woff2` — weight 400
- `/fonts/JuiceMonumentGroteskMono-Regular.woff2` — Juice Mono

**Fluid font sizing:**
```css
html { font-size: calc(0.625rem + 0.4167vw); }
/* Tablet 768-1440: */ font-size: calc(0.8127rem + 0.2081vw);
/* Mobile ≤768: */ font-size: 16px;
```

**Type scale (desktop):**
- h1: 3.5rem / h2: 3rem / h3: 2.5rem / h4: 2rem / h5: 1.5rem / h6: 1.25rem
- All headings: weight 400, line-height 1.1-1.25
- p: 1.13rem, weight 300, line-height 1.4

### Spacing

**Section padding classes:**
- `.py-section-sm`: 4rem top/bottom (mobile: 3rem)
- `.py-section-md`: 9rem top/bottom (mobile: 4rem)
- `.py-section-lg`: 10rem top/bottom (mobile: 4rem)
- `.py-section-xl`: 14rem top/bottom (mobile: 7rem)

### Responsive Breakpoints
- xs: 480px / sm: 640px / md: 768px / lg: 1024px / xl: 1280px / 2xl: 1536px

---

## Effects Breakdown

| Effect | Implementation | Complexity | Cloneable? |
|---|---|---|---|
| Animated loader | 10 SVG frames cycled with GSAP, 0.125s per frame, exits with y: '-100%' | Medium | Yes |
| Custom cursor | GSAP-tracked fixed yellow pill, label swaps on data-custom-cursor elements | Low | Yes |
| Mix-blend-difference header | CSS `mix-blend-mode: difference` on sticky header | Low | Yes |
| Background color transitions | IntersectionObserver on data-bg-color sections, body class swap | Low | Yes |
| Ball (Rive) | `.riv` file, interactive spin state machine — NOT cloneable without .riv asset | High | Partial |
| Hand hide on scroll | GSAP ScrollTrigger: `y: '110%'` when `.header-banner-wrapper` scrolls +24px | Low | Yes |
| Ball parallax | GSAP ScrollTrigger scrub:2 — ball moves `y: '-150vh', scale: 1.2` as hero exits | Low | Yes |
| Animated text | DOM split into word spans, staggered opacity+y reveal on scroll | Low | Yes |
| Card reveal | GSAP ScrollTrigger: opacity 0→1, y 25%→0, duration 0.8s, circ.out | Low | Yes |
| Slot machine | GSAP: 3 icon columns animate y randomly with circ.in then circ.out | Medium | Yes |
| Off-canvas slide menu | CSS transform translateX(100%) → 0, Lenis pause/resume | Low | Yes |
| Video lazy load | `data-src` → `.src` on window load via requestIdleCallback | Low | Yes |
| Image hover scale | CSS: `transform: scale(1.08)` on parent `a:hover figure img` | Low | Yes |
| Link underline sweep | `::after` pseudo-element width 100%→0 on hover | Low | Yes |

---

## Implementation Details

### Loader
```javascript
// 10 SVG frames at /_astro/1.svg through /_astro/10.svg
// GSAP timeline: 0.125s per frame
// Progress values calculated with non-linear jitter function (never perfectly linear)
// Exits: images fade out → wrapper slides y: '-100%' with power3.inOut
// sessionStorage prevents replay on navigation
```

### Background Color Switching
```javascript
// Each section has data-bg-color="bg-brand-green" etc.
// IntersectionObserver with threshold:0.5
// On intersect: remove all bg-brand-* classes, add new one
// body transition handles the smooth color shift
```

### Custom Cursor
```javascript
// GSAP tracks pointermove to a fixed div (the yellow pill)
// data-custom-cursor elements: mouseenter shows cursor with label, mouseleave hides
// Rive ball fires custom 'rive-hover' events with { isHovering, cursorText, selector }
// cursor-grab / cursor-grabbing classes on body during ball interaction
```

### Ball Parallax
```javascript
// GSAP ScrollTrigger with scrub: 2
// trigger: '.home-hero', start: 'bottom 90%', end: 'bottom 50%'
// animation: ball y: '-150vh', scale: 1.2
```

### Slot Machine
```javascript
// 3 columns of icon stacks
// On viewport entry (once): each column item gets random y target
//   y = (Math.floor(Math.random() * 23) + 8) * 48 * -1
// Two-phase: circ.in to 70% of target, then circ.out to full target
// Staggered by column index * 0.2s
```

---

## Assets Needed to Recreate

1. **Riposte font** — Licensed. Exact font from Pangram Pangram Foundry. Alternative: `Inter` (free) or `Plus Jakarta Sans`
2. **Juice Mono font** — Custom. Alternative: `JetBrains Mono` or `Space Mono`
3. **10 loader SVG frames** (`/_astro/1.svg` through `10.svg`) — From local mirror
4. **Hand SVG** (`/_astro/hand.svg`) — From local mirror
5. **Project images** — Webp files from local mirror (Upwork, F1, Harpie, Nauwork, Raised)
6. **Rive ball** (`/rive/spinning_v4.riv`) — NOT in mirror, requires original asset
7. **Team video** (`/video/team-video-hp.mp4`) — Not mirrored, use placeholder

---

## Build Plan

### React Clone Stack
- **Framework**: React 18 + TypeScript + Vite
- **Styling**: TailwindCSS v3 (extend with brand tokens)
- **Animation**: GSAP + ScrollTrigger
- **Smooth scroll**: Lenis

### NPM Packages
```bash
npm install gsap lenis
```

### Section-by-Section Build Order

**1. Global Setup**
- tailwind.config.js: add brand colors, font stacks, section spacing
- index.css: @font-face, Lenis reset, body transitions, component styles

**2. Loader**
- 10 image frames, GSAP timeline, progress counter, session storage guard

**3. Custom Cursor**
- Fixed yellow pill div, GSAP pointermove tracking, data-custom-cursor bindings

**4. Header**
- Sticky, mix-blend-difference, hamburger → slide menu translateX
- Lenis stop/start on menu open/close

**5. Hero**
- Large JUICE wordmark SVG
- Eastern time clock with setInterval
- Ball (Rive substitute: CSS radial gradient sphere)
- Hand SVG with scroll-triggered hide
- Ball parallax via ScrollTrigger scrub

**6. Background color switcher hook**
- IntersectionObserver on all [data-bg-color] sections
- Swaps body class for smooth transitions

**7. About section**
- Animated text (word split + stagger)
- Video player with lazy load + IntersectionObserver play/pause

**8. Work section**
- CardReveal wrapper (ScrollTrigger opacity+y)
- SlotMachine (3 icon columns, GSAP random y animation)
- Video + image cards

**9. Capabilities section (dark)**
- AnimatedText headline
- Services grid (3 columns: Branding, Web & Apps, Marketing)

**10. Latest section**
- Blog post list with reveal animations

**11. Footer**
- Custom "juice" wordmark SVG (different style from hero)
- CTA + nav columns + copyright bar

---

## Notes
- The Rive `.riv` file cannot be cloned — substitute with a CSS/Canvas animated ball
- Vimeo video URLs in original are time-limited signed URLs; use local video files for clone
- Header uses `mix-blend-mode: difference` which inverts against body bg — ensure bg color `--bg-color` CSS variable is always set
- No noise/grain overlay on this site (contrary to many award sites)
- No SplitText plugin (GSAP Club) — text splitting is done manually with word spans
