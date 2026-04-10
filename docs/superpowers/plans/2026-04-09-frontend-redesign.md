# Frontend Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Rebuild the MarketMoney frontend from scratch as a cinematic scroll-driven storytelling experience with a continuous dual-video background, aa.png-derived color palette, and frosted-glass campaign cards.

**Architecture:** The Marketplace landing page uses a fixed full-bleed video background driven by scroll position (`video.currentTime` scrubbing). A 350vh scroll track sits above the fixed video; a `useScrollProgress` hook maps scrollY → 0–1 progress → chapter text and video time. After the scroll track, the campaigns section sits normally in document flow, still over the video (which freezes at its last frame). All other pages use the same palette but a standard solid background.

**Tech Stack:** React 18, TypeScript, Vite, TailwindCSS v3, React Router v6. No new dependencies needed.

---

## File Map

| File | Action | Responsibility |
|---|---|---|
| `frontend/public/v1.mp4` | Copy from root | Chapter 1–2 video |
| `frontend/public/v2.mp4` | Copy from root | Chapter 2–3 video |
| `frontend/tailwind.config.js` | Modify | New aa.png color tokens, keep font families |
| `frontend/src/index.css` | Rewrite | New CSS variables, button/field/utility classes |
| `frontend/src/lib/scrollUtils.ts` | Create | Pure scroll math: progress, chapter index, video time |
| `frontend/src/hooks/useScrollProgress.ts` | Create | React hook: returns live scroll progress 0–1 |
| `frontend/src/components/ScrollVideo.tsx` | Create | Fixed full-bleed dual-video with inward mask |
| `frontend/src/components/StoryChapter.tsx` | Create | Centered chapter text, fades by scroll progress |
| `frontend/src/components/FloatingIcons.tsx` | Create | Drifting frosted-glass social icon pills |
| `frontend/src/components/layout/Navbar.tsx` | Rewrite | Glass transparent navbar |
| `frontend/src/components/layout/Footer.tsx` | Create | Minimal solid footer |
| `frontend/src/components/ui/Button.tsx` | Rewrite | New palette variants |
| `frontend/src/components/ui/Badge.tsx` | Rewrite | New palette |
| `frontend/src/components/ui/Card.tsx` | Rewrite | Glass surface card |
| `frontend/src/components/ui/Input.tsx` | Rewrite | New palette |
| `frontend/src/components/CampaignCard.tsx` | Rewrite | Glass row on video background |
| `frontend/src/pages/Marketplace.tsx` | Rewrite | Scroll story + campaigns |
| `frontend/src/pages/CampaignDetail.tsx` | Update | Palette swap |
| `frontend/src/pages/Login.tsx` | Update | Palette swap |
| `frontend/src/pages/Dashboard.tsx` | Update | Palette swap |
| `frontend/src/pages/ProductNew.tsx` | Update | Palette swap |
| `frontend/src/pages/CampaignNew.tsx` | Update | Palette swap |
| `frontend/src/pages/CampaignManage.tsx` | Update | Palette swap |
| `frontend/src/pages/OwnerLogin.tsx` | Update | Palette swap |
| `frontend/src/App.tsx` | Update | Remove Ticker, add Footer |
| `frontend/src/hooks/useScrollReveal.ts` | Delete | Replaced by useScrollProgress |
| `frontend/src/components/layout/Ticker.tsx` | Delete | Removed from design |

---

## Task 1: Copy video files and update Tailwind config

**Files:**
- Copy: `frontend/public/v1.mp4`, `frontend/public/v2.mp4`
- Modify: `frontend/tailwind.config.js`

- [ ] **Step 1: Copy video files to frontend/public**

```bash
cp /Users/0xprinc/Desktop/marketmoney/v1.mp4 /Users/0xprinc/Desktop/marketmoney/frontend/public/v1.mp4
cp /Users/0xprinc/Desktop/marketmoney/v2.mp4 /Users/0xprinc/Desktop/marketmoney/frontend/public/v2.mp4
```

Expected: both files appear in `frontend/public/`.

- [ ] **Step 2: Replace tailwind.config.js with new palette**

```js
/** @type {import('tailwindcss').Config} */
export default {
  content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}'],
  theme: {
    extend: {
      colors: {
        'bg-deep':   '#0e0b22',
        'bg-mid':    '#1e1840',
        'bg-violet': '#2e2468',
        'violet':    '#3a2878',
        'lavender':  '#9080c8',
        'rose-accent': '#c87898',
        'gold':      '#f0c040',
        'gold-dim':  '#c9a030',
        'star-white': '#e8f0ff',
        'text-muted': '#c8b8e8',
        'earth':     '#4a5c38',
      },
      fontFamily: {
        display: ['"Fraunces"', 'Georgia', 'serif'],
        sans:    ['"Onest"', 'ui-sans-serif', 'system-ui', 'sans-serif'],
        mono:    ['"JetBrains Mono"', '"Fira Code"', 'ui-monospace', 'monospace'],
      },
      animation: {
        'fade-up':    'fadeUp 0.7s cubic-bezier(0.16,1,0.3,1) forwards',
        'fade-in':    'fadeIn 0.5s ease forwards',
        'drift-1':    'drift1 8s ease-in-out infinite',
        'drift-2':    'drift2 11s ease-in-out infinite',
        'drift-3':    'drift3 9s ease-in-out infinite',
        shimmer:      'shimmer 1.8s ease-in-out infinite',
      },
      keyframes: {
        fadeUp: {
          from: { opacity: '0', transform: 'translateY(20px)' },
          to:   { opacity: '1', transform: 'translateY(0)' },
        },
        fadeIn: {
          from: { opacity: '0' },
          to:   { opacity: '1' },
        },
        drift1: {
          '0%,100%': { transform: 'translate(0px, 0px)' },
          '50%':     { transform: 'translate(8px, -12px)' },
        },
        drift2: {
          '0%,100%': { transform: 'translate(0px, 0px)' },
          '50%':     { transform: 'translate(-10px, 8px)' },
        },
        drift3: {
          '0%,100%': { transform: 'translate(0px, 0px)' },
          '50%':     { transform: 'translate(6px, 10px)' },
        },
        shimmer: {
          '0%':   { backgroundPosition: '-200% 0' },
          '100%': { backgroundPosition: '200% 0' },
        },
      },
    },
  },
  plugins: [],
};
```

- [ ] **Step 3: Verify TypeScript compiles**

```bash
cd /Users/0xprinc/Desktop/marketmoney/frontend && npm run lint
```

Expected: no errors (or only existing errors unrelated to tailwind).

- [ ] **Step 4: Commit**

```bash
cd /Users/0xprinc/Desktop/marketmoney
git add frontend/public/v1.mp4 frontend/public/v2.mp4 frontend/tailwind.config.js
git commit -m "feat: add video assets and new aa.png color palette to tailwind"
```

---

## Task 2: Rewrite index.css with new design tokens

**Files:**
- Rewrite: `frontend/src/index.css`

- [ ] **Step 1: Replace index.css entirely**

```css
@import url('https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,100..900;1,9..144,100..900&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Onest:wght@300;400;500;600;700;800;900&display=swap');
@import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500&display=swap');

@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    --bg-deep:    #0e0b22;
    --bg-mid:     #1e1840;
    --bg-violet:  #2e2468;
    --violet:     #3a2878;
    --lavender:   #9080c8;
    --rose-accent:#c87898;
    --gold:       #f0c040;
    --gold-dim:   #c9a030;
    --star-white: #e8f0ff;
    --text-muted: #c8b8e8;
    --earth:      #4a5c38;
  }

  *, *::before, *::after { box-sizing: border-box; }

  html {
    scroll-behavior: smooth;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
  }

  body {
    background: var(--bg-deep);
    color: var(--star-white);
    font-family: 'Onest', ui-sans-serif, system-ui, sans-serif;
    line-height: 1.6;
  }

  @font-face { font-family: 'Fraunces'; font-display: swap; }
  @font-face { font-family: 'Onest';    font-display: swap; }

  ::-webkit-scrollbar { width: 5px; height: 5px; }
  ::-webkit-scrollbar-track { background: var(--bg-deep); }
  ::-webkit-scrollbar-thumb { background: var(--bg-violet); border-radius: 3px; }
  ::-webkit-scrollbar-thumb:hover { background: var(--lavender); }

  :focus-visible { outline: 2px solid var(--gold); outline-offset: 2px; }
  :focus:not(:focus-visible) { outline: none; }
  ::selection { background: var(--gold); color: var(--bg-deep); }
}

@layer components {
  /* ── Buttons ── */
  .btn {
    @apply inline-flex items-center justify-center gap-2 font-semibold transition-all duration-150 active:scale-[0.97] disabled:opacity-40 disabled:cursor-not-allowed select-none;
  }

  .btn-gold {
    @apply btn rounded-full bg-gold text-bg-deep hover:bg-gold-dim;
  }

  .btn-ghost-light {
    @apply btn rounded-full bg-white/8 border border-white/15 text-star-white hover:bg-white/12;
  }

  .btn-outline-rose {
    @apply btn rounded-full border border-rose-accent/40 text-rose-accent hover:bg-rose-accent/10 hover:border-rose-accent;
  }

  .btn-danger {
    @apply btn rounded-full bg-red-800/80 text-star-white hover:bg-red-700;
  }

  .btn-sm  { @apply px-4 py-1.5 text-xs; }
  .btn-md  { @apply px-5 py-2.5 text-sm; }
  .btn-lg  { @apply px-7 py-3.5 text-base; }

  /* ── Form fields ── */
  .field-base {
    @apply w-full rounded-lg border border-lavender/20 bg-bg-mid px-3.5 py-2.5 text-sm text-star-white placeholder-lavender/50
           transition-all duration-150
           focus:border-lavender/50 focus:outline-none focus:ring-1 focus:ring-gold/30;
  }
  .field-error { @apply border-red-500/60 focus:ring-red-500/20; }

  /* ── Glass surface ── */
  .glass {
    background: rgba(14, 11, 34, 0.70);
    backdrop-filter: blur(14px);
    -webkit-backdrop-filter: blur(14px);
    border: 1px solid rgba(144, 128, 200, 0.16);
    border-radius: 10px;
  }

  /* ── Skeleton loader ── */
  .skeleton {
    background: linear-gradient(90deg, var(--bg-mid) 25%, var(--bg-violet) 50%, var(--bg-mid) 75%);
    background-size: 200% 100%;
    animation: shimmer 1.8s ease-in-out infinite;
    border-radius: 6px;
  }

  /* ── Label overline ── */
  .label-overline {
    @apply text-[11px] font-mono font-semibold uppercase tracking-[0.22em] text-lavender;
  }
}

@layer utilities {
  /* Video inward mask — applied as overlay div over the video */
  .video-inward-mask {
    background: radial-gradient(
      ellipse 85% 85% at 50% 40%,
      transparent 20%,
      rgba(14, 11, 34, 0.45) 70%,
      rgba(14, 11, 34, 0.80) 100%
    );
  }

  .video-feather-top {
    background: linear-gradient(to bottom, rgba(14,11,34,0.65), transparent);
  }

  .video-feather-bottom {
    background: linear-gradient(to top, rgba(14,11,34,0.95), transparent);
  }

  .tabular { font-variant-numeric: tabular-nums; }
}

@keyframes shimmer {
  0%   { background-position: -200% 0; }
  100% { background-position:  200% 0; }
}
```

- [ ] **Step 2: Verify TypeScript compiles**

```bash
cd /Users/0xprinc/Desktop/marketmoney/frontend && npm run lint
```

Expected: no new errors.

- [ ] **Step 3: Commit**

```bash
cd /Users/0xprinc/Desktop/marketmoney
git add frontend/src/index.css
git commit -m "feat: rewrite index.css with aa.png design tokens"
```

---

## Task 3: Create scroll math utility and hook

**Files:**
- Create: `frontend/src/lib/scrollUtils.ts`
- Create: `frontend/src/hooks/useScrollProgress.ts`

- [ ] **Step 1: Create `frontend/src/lib/scrollUtils.ts`**

```ts
/** Total page height occupied by the scroll-driven story track (in vh units) */
export const STORY_VH = 350;

/**
 * Given current scrollY and window innerHeight, returns story progress 0–1.
 * Returns 0 if above the track, 1 if below it.
 */
export function getStoryProgress(scrollY: number, innerHeight: number): number {
  const trackHeight = (STORY_VH / 100) * innerHeight;
  return Math.min(1, Math.max(0, scrollY / trackHeight));
}

/**
 * Maps story progress to v1 currentTime.
 * v1 plays for progress 0–0.5.
 */
export function getV1Time(progress: number, v1Duration: number): number {
  const p = Math.min(1, Math.max(0, progress * 2)); // 0→1 across first half
  return p * v1Duration;
}

/**
 * Maps story progress to v2 currentTime.
 * v2 plays for progress 0.5–1.0.
 */
export function getV2Time(progress: number, v2Duration: number): number {
  const p = Math.min(1, Math.max(0, (progress - 0.5) * 2)); // 0→1 across second half
  return p * v2Duration;
}

/**
 * Returns opacity for a chapter given current progress.
 * Each chapter occupies 1/3 of the 0–1 range with 0.05 fade margin.
 */
export function getChapterOpacity(progress: number, chapterIndex: number): number {
  const start = chapterIndex / 3;
  const end   = (chapterIndex + 1) / 3;
  const fade  = 0.06;

  if (progress < start - fade || progress > end + fade) return 0;
  if (progress < start) return (progress - (start - fade)) / fade;
  if (progress > end)   return 1 - (progress - end) / fade;
  return 1;
}
```

- [ ] **Step 2: Create `frontend/src/hooks/useScrollProgress.ts`**

```ts
import { useState, useEffect } from 'react';
import { getStoryProgress } from '../lib/scrollUtils';

/**
 * Returns story scroll progress 0–1 based on scrollY vs. the story track height.
 * Updates on every scroll event (throttled with rAF).
 */
export function useScrollProgress(): number {
  const [progress, setProgress] = useState(0);

  useEffect(() => {
    let rafId: number;

    const onScroll = () => {
      cancelAnimationFrame(rafId);
      rafId = requestAnimationFrame(() => {
        setProgress(getStoryProgress(window.scrollY, window.innerHeight));
      });
    };

    window.addEventListener('scroll', onScroll, { passive: true });
    return () => {
      window.removeEventListener('scroll', onScroll);
      cancelAnimationFrame(rafId);
    };
  }, []);

  return progress;
}
```

- [ ] **Step 3: Verify TypeScript compiles**

```bash
cd /Users/0xprinc/Desktop/marketmoney/frontend && npm run lint
```

Expected: no errors.

- [ ] **Step 4: Commit**

```bash
cd /Users/0xprinc/Desktop/marketmoney
git add frontend/src/lib/scrollUtils.ts frontend/src/hooks/useScrollProgress.ts
git commit -m "feat: add scroll math utils and useScrollProgress hook"
```

---

## Task 4: Build ScrollVideo component

**Files:**
- Create: `frontend/src/components/ScrollVideo.tsx`

- [ ] **Step 1: Create `frontend/src/components/ScrollVideo.tsx`**

```tsx
import { useRef, useEffect } from 'react';
import { STORY_VH, getV1Time, getV2Time } from '../lib/scrollUtils';

interface Props {
  progress: number;       // 0–1 from useScrollProgress
  children?: React.ReactNode; // overlaid content (chapters, navbar)
}

/**
 * Full-bleed fixed video background driven by scroll progress.
 * Renders two <video> elements (v1, v2) and sets currentTime based on progress.
 * Children are rendered as a fixed overlay on top of the video.
 */
export function ScrollVideo({ progress, children }: Props) {
  const v1Ref = useRef<HTMLVideoElement>(null);
  const v2Ref = useRef<HTMLVideoElement>(null);

  // Drive video currentTime from scroll progress
  useEffect(() => {
    const v1 = v1Ref.current;
    const v2 = v2Ref.current;
    if (!v1 || !v2) return;

    if (v1.readyState >= 1) {
      v1.currentTime = getV1Time(progress, v1.duration);
    }
    if (v2.readyState >= 1) {
      v2.currentTime = getV2Time(progress, v2.duration);
    }
  }, [progress]);

  return (
    <>
      {/* Fixed video container — stays in viewport as page scrolls */}
      <div className="fixed inset-0 z-0 overflow-hidden">
        {/* v1: plays for progress 0–0.5 */}
        <video
          ref={v1Ref}
          src="/v1.mp4"
          preload="auto"
          muted
          playsInline
          style={{
            position: 'absolute',
            inset: 0,
            width: '100%',
            height: '100%',
            objectFit: 'cover',
            opacity: progress <= 0.5 ? 1 : 0,
            transition: 'opacity 0.4s ease',
          }}
        />

        {/* v2: plays for progress 0.5–1.0 */}
        <video
          ref={v2Ref}
          src="/v2.mp4"
          preload="auto"
          muted
          playsInline
          style={{
            position: 'absolute',
            inset: 0,
            width: '100%',
            height: '100%',
            objectFit: 'cover',
            opacity: progress > 0.5 ? 1 : 0,
            transition: 'opacity 0.4s ease',
          }}
        />

        {/* Inward radial gradient mask — edges blend into page bg */}
        <div className="absolute inset-0 video-inward-mask pointer-events-none" />

        {/* Top feather */}
        <div className="absolute top-0 left-0 right-0 h-16 video-feather-top pointer-events-none" />

        {/* Bottom feather */}
        <div className="absolute bottom-0 left-0 right-0 h-28 video-feather-bottom pointer-events-none" />
      </div>

      {/* Fixed overlay: children (navbar, chapter text, etc.) */}
      <div className="fixed inset-0 z-10 pointer-events-none">
        <div className="pointer-events-auto h-full">
          {children}
        </div>
      </div>

      {/* Scroll track — the page height that drives the video */}
      <div style={{ height: `${STORY_VH}vh` }} aria-hidden="true" />
    </>
  );
}
```

- [ ] **Step 2: Verify TypeScript compiles**

```bash
cd /Users/0xprinc/Desktop/marketmoney/frontend && npm run lint
```

Expected: no errors.

- [ ] **Step 3: Commit**

```bash
cd /Users/0xprinc/Desktop/marketmoney
git add frontend/src/components/ScrollVideo.tsx
git commit -m "feat: add ScrollVideo component with dual-video currentTime scrubbing"
```

---

## Task 5: Build StoryChapter component

**Files:**
- Create: `frontend/src/components/StoryChapter.tsx`

- [ ] **Step 1: Create `frontend/src/components/StoryChapter.tsx`**

```tsx
import { getChapterOpacity } from '../lib/scrollUtils';

interface Props {
  progress: number;
  chapterIndex: number; // 0, 1, or 2
  label: string;
  labelColor: string;   // tailwind text color class e.g. 'text-gold'
  headline: React.ReactNode; // can include <em> for gold accent
  body: string;
  cta?: React.ReactNode;
}

/**
 * Centered chapter text overlay. Fades in/out based on scroll progress.
 * Positioned in the upper 60% of the fixed viewport.
 */
export function StoryChapter({
  progress,
  chapterIndex,
  label,
  labelColor,
  headline,
  body,
  cta,
}: Props) {
  const opacity = getChapterOpacity(progress, chapterIndex);

  return (
    <div
      className="absolute inset-x-0 flex flex-col items-center text-center px-6 pointer-events-none"
      style={{
        top: '18vh',
        opacity,
        transition: 'opacity 0.3s ease',
        pointerEvents: opacity > 0.5 ? 'auto' : 'none',
      }}
    >
      {/* Chapter label */}
      <p className={`label-overline ${labelColor} mb-4`}>{label}</p>

      {/* Headline */}
      <h2
        className="font-display font-black text-star-white leading-[1.05] mb-4"
        style={{
          fontSize: 'clamp(2rem, 5vw, 3.5rem)',
          textShadow: '0 2px 32px rgba(14,11,34,0.95), 0 0 60px rgba(14,11,34,0.7)',
        }}
      >
        {headline}
      </h2>

      {/* Body */}
      <p
        className="text-text-muted leading-relaxed max-w-sm"
        style={{
          fontSize: 'clamp(0.85rem, 1.5vw, 1rem)',
          textShadow: '0 1px 12px rgba(14,11,34,0.9)',
        }}
      >
        {body}
      </p>

      {/* Optional CTA (chapter 3 only) */}
      {cta && <div className="mt-7 flex gap-3 justify-center pointer-events-auto">{cta}</div>}
    </div>
  );
}
```

- [ ] **Step 2: Verify TypeScript compiles**

```bash
cd /Users/0xprinc/Desktop/marketmoney/frontend && npm run lint
```

Expected: no errors.

- [ ] **Step 3: Commit**

```bash
cd /Users/0xprinc/Desktop/marketmoney
git add frontend/src/components/StoryChapter.tsx
git commit -m "feat: add StoryChapter component with scroll-driven fade"
```

---

## Task 6: Build FloatingIcons component

**Files:**
- Create: `frontend/src/components/FloatingIcons.tsx`

- [ ] **Step 1: Create `frontend/src/components/FloatingIcons.tsx`**

```tsx
/**
 * Drifting frosted-glass social engagement icon pills.
 * Positioned absolutely in the middle viewport area.
 * Uses CSS keyframe drift animations (3 variants).
 */
const ICONS = [
  { icon: '♥', count: '142', top: '32%', left: '8%',  animation: 'drift-1', delay: '0s'   },
  { icon: '↻', count: '38',  top: '24%', right: '10%', animation: 'drift-2', delay: '1.5s' },
  { icon: '💬', count: '21', top: '44%', left: '5%',  animation: 'drift-3', delay: '0.8s' },
  { icon: '♥', count: '89',  top: '28%', right: '7%', animation: 'drift-1', delay: '2.2s' },
  { icon: '↻', count: '56',  top: '50%', left: '11%', animation: 'drift-2', delay: '3.1s' },
  { icon: '💬', count: '14', top: '38%', right: '12%', animation: 'drift-3', delay: '1.1s' },
];

export function FloatingIcons() {
  return (
    <div className="absolute inset-0 pointer-events-none overflow-hidden">
      {ICONS.map((item, i) => (
        <div
          key={i}
          className={`absolute animate-${item.animation}`}
          style={{
            top: item.top,
            left: item.left,
            right: item.right,
            animationDelay: item.delay,
          }}
        >
          <div
            className="flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-bold"
            style={{
              background: 'rgba(20, 30, 100, 0.40)',
              backdropFilter: 'blur(8px)',
              WebkitBackdropFilter: 'blur(8px)',
              border: '1px solid rgba(100, 160, 255, 0.30)',
              color: '#a0c8ff',
            }}
          >
            <span>{item.icon}</span>
            <span>{item.count}</span>
          </div>
        </div>
      ))}
    </div>
  );
}
```

- [ ] **Step 2: Verify TypeScript compiles**

```bash
cd /Users/0xprinc/Desktop/marketmoney/frontend && npm run lint
```

- [ ] **Step 3: Commit**

```bash
cd /Users/0xprinc/Desktop/marketmoney
git add frontend/src/components/FloatingIcons.tsx
git commit -m "feat: add FloatingIcons drifting social pill component"
```

---

## Task 7: Rebuild Navbar and create Footer

**Files:**
- Rewrite: `frontend/src/components/layout/Navbar.tsx`
- Create: `frontend/src/components/layout/Footer.tsx`
- Delete: `frontend/src/components/layout/Ticker.tsx`

- [ ] **Step 1: Rewrite Navbar.tsx**

```tsx
import { Link, useNavigate } from 'react-router-dom';
import { useAuth } from '../../contexts/AuthContext';

interface Props {
  /** When true, navbar is inside the fixed video overlay — use absolute positioning */
  inVideoOverlay?: boolean;
}

export function Navbar({ inVideoOverlay = false }: Props) {
  const { account, logout } = useAuth();
  const navigate = useNavigate();

  return (
    <header
      className={`${inVideoOverlay ? 'absolute' : 'sticky'} top-0 left-0 right-0 z-50`}
      style={{
        background: 'rgba(14, 11, 34, 0.30)',
        backdropFilter: 'blur(16px)',
        WebkitBackdropFilter: 'blur(16px)',
        borderBottom: '1px solid rgba(255, 255, 255, 0.05)',
      }}
    >
      <div className="mx-auto flex max-w-7xl items-center justify-between px-5 py-4 sm:px-8">
        <Link to="/" className="group flex items-baseline gap-0">
          <span className="font-display font-black text-star-white text-xl tracking-tight leading-none group-hover:opacity-80 transition-opacity">
            Market
          </span>
          <span className="font-display font-black text-gold text-xl tracking-tight leading-none group-hover:opacity-80 transition-opacity">
            Money
          </span>
        </Link>

        <div className="flex items-center gap-2">
          {account ? (
            <>
              <Link
                to="/dashboard"
                className="hidden sm:flex items-center gap-2 px-3 py-1.5 rounded-full text-sm text-text-muted hover:text-star-white hover:bg-white/8 transition-colors"
              >
                <span className="h-1.5 w-1.5 rounded-full bg-gold" />
                {account.x_username ? `@${account.x_username}` : account.email}
              </Link>
              <button
                onClick={() => { logout(); navigate('/'); }}
                className="btn-ghost-light btn-sm"
              >
                Sign out
              </button>
            </>
          ) : (
            <Link to="/login" className="btn-gold btn-sm">
              Get in →
            </Link>
          )}
        </div>
      </div>
    </header>
  );
}
```

- [ ] **Step 2: Create Footer.tsx**

```tsx
import { Link } from 'react-router-dom';

export function Footer() {
  return (
    <footer className="bg-bg-mid border-t border-lavender/10 py-10">
      <div className="mx-auto max-w-7xl px-5 sm:px-8 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-6">
        <div>
          <p className="font-display font-black text-star-white text-xl">
            Market<span className="text-gold">Money</span>
          </p>
          <p className="text-lavender text-xs mt-1">
            © {new Date().getFullYear()} MarketMoney. All rights reserved.
          </p>
        </div>
        <div className="flex gap-6">
          <Link to="/" className="text-lavender hover:text-star-white transition-colors text-sm">
            Marketplace
          </Link>
          <Link to="/login" className="text-lavender hover:text-star-white transition-colors text-sm">
            Sign in
          </Link>
        </div>
      </div>
    </footer>
  );
}
```

- [ ] **Step 3: Delete Ticker.tsx**

```bash
rm /Users/0xprinc/Desktop/marketmoney/frontend/src/components/layout/Ticker.tsx
```

- [ ] **Step 4: Verify TypeScript compiles**

```bash
cd /Users/0xprinc/Desktop/marketmoney/frontend && npm run lint
```

Expected: may show Ticker import error in App.tsx — will be fixed in Task 11.

- [ ] **Step 5: Commit**

```bash
cd /Users/0xprinc/Desktop/marketmoney
git add frontend/src/components/layout/Navbar.tsx frontend/src/components/layout/Footer.tsx
git rm frontend/src/components/layout/Ticker.tsx
git commit -m "feat: rebuild glass Navbar, add Footer, remove Ticker"
```

---

## Task 8: Rebuild UI primitives

**Files:**
- Rewrite: `frontend/src/components/ui/Button.tsx`
- Rewrite: `frontend/src/components/ui/Badge.tsx`
- Rewrite: `frontend/src/components/ui/Card.tsx`
- Rewrite: `frontend/src/components/ui/Input.tsx`

- [ ] **Step 1: Rewrite Button.tsx**

```tsx
import type { ButtonHTMLAttributes } from 'react';

interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'gold' | 'ghost-light' | 'outline-rose' | 'danger';
  size?: 'sm' | 'md' | 'lg';
  loading?: boolean;
}

const variants: Record<string, string> = {
  gold:         'btn-gold',
  'ghost-light':'btn-ghost-light',
  'outline-rose':'btn-outline-rose',
  danger:       'btn-danger',
};

const sizes: Record<string, string> = {
  sm: 'btn-sm',
  md: 'btn-md',
  lg: 'btn-lg',
};

export function Button({
  variant = 'gold',
  size = 'md',
  loading,
  disabled,
  children,
  className = '',
  ...props
}: ButtonProps) {
  return (
    <button
      {...props}
      disabled={disabled || loading}
      className={`${variants[variant]} ${sizes[size]} ${className}`}
    >
      {loading && (
        <svg className="h-3.5 w-3.5 animate-spin" fill="none" viewBox="0 0 24 24">
          <circle className="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" strokeWidth="4" />
          <path className="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v8H4z" />
        </svg>
      )}
      {children}
    </button>
  );
}
```

- [ ] **Step 2: Rewrite Badge.tsx**

```tsx
interface BadgeProps {
  children: React.ReactNode;
  variant?: 'gold' | 'rose' | 'lavender';
  className?: string;
}

const variants: Record<string, string> = {
  gold:    'bg-gold/12 border border-gold/25 text-gold',
  rose:    'bg-rose-accent/12 border border-rose-accent/25 text-rose-accent',
  lavender:'bg-lavender/12 border border-lavender/25 text-lavender',
};

export function Badge({ children, variant = 'lavender', className = '' }: BadgeProps) {
  return (
    <span className={`inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold ${variants[variant]} ${className}`}>
      {children}
    </span>
  );
}
```

- [ ] **Step 3: Rewrite Card.tsx**

```tsx
interface CardProps {
  children: React.ReactNode;
  className?: string;
  glass?: boolean;
}

export function Card({ children, className = '', glass = false }: CardProps) {
  if (glass) {
    return (
      <div className={`glass ${className}`}>
        {children}
      </div>
    );
  }
  return (
    <div className={`bg-bg-mid border border-lavender/15 rounded-xl ${className}`}>
      {children}
    </div>
  );
}
```

- [ ] **Step 4: Rewrite Input.tsx**

```tsx
import type { InputHTMLAttributes } from 'react';

interface InputProps extends InputHTMLAttributes<HTMLInputElement> {
  error?: boolean;
  label?: string;
}

export function Input({ error, label, className = '', id, ...props }: InputProps) {
  return (
    <div className="w-full">
      {label && (
        <label htmlFor={id} className="block text-xs font-medium text-text-muted mb-1.5">
          {label}
        </label>
      )}
      <input
        id={id}
        className={`field-base ${error ? 'field-error' : ''} ${className}`}
        {...props}
      />
    </div>
  );
}
```

- [ ] **Step 5: Verify TypeScript compiles**

```bash
cd /Users/0xprinc/Desktop/marketmoney/frontend && npm run lint
```

- [ ] **Step 6: Commit**

```bash
cd /Users/0xprinc/Desktop/marketmoney
git add frontend/src/components/ui/
git commit -m "feat: rebuild UI primitives with new aa.png palette"
```

---

## Task 9: Rebuild CampaignCard as glass row

**Files:**
- Rewrite: `frontend/src/components/CampaignCard.tsx`

- [ ] **Step 1: Rewrite CampaignCard.tsx**

```tsx
import { Link } from 'react-router-dom';
import type { MarketplaceCampaign } from '../types';

function formatDiscount(type: string, value: number): string {
  if (type === 'percentage') return `${value}% off`;
  if (type === 'flat') return `$${value} off`;
  return 'Free trial';
}

interface Props {
  campaign: MarketplaceCampaign;
  index: number;
}

export function CampaignCard({ campaign, index }: Props) {
  const daysLeft = Math.ceil(
    (new Date(campaign.ends_at).getTime() - Date.now()) / 86400000
  );
  const isUrgent = daysLeft <= 3;

  return (
    <Link to={`/campaign/${campaign.id}`} className="block group">
      <div
        className="flex items-center gap-4 px-4 py-3.5 rounded-xl mb-2 transition-all duration-150 group-hover:border-lavender/35"
        style={{
          background: 'rgba(14, 11, 34, 0.70)',
          backdropFilter: 'blur(14px)',
          WebkitBackdropFilter: 'blur(14px)',
          border: '1px solid rgba(144, 128, 200, 0.16)',
        }}
      >
        {/* Index */}
        <span className="font-mono text-xs text-lavender/50 tabular w-6 shrink-0">
          {String(index + 1).padStart(2, '0')}
        </span>

        {/* Logo */}
        {campaign.product_logo_url ? (
          <div className="h-8 w-8 shrink-0 rounded-lg overflow-hidden">
            <img src={campaign.product_logo_url} alt={campaign.product_name} className="h-full w-full object-cover" />
          </div>
        ) : (
          <div className="h-8 w-8 shrink-0 rounded-lg bg-gold flex items-center justify-center font-display font-black text-bg-deep text-sm">
            {campaign.product_name[0].toUpperCase()}
          </div>
        )}

        {/* Product info */}
        <div className="flex-1 min-w-0">
          <p className="text-sm font-semibold text-star-white truncate">
            {campaign.product_name}
            {campaign.slots_remaining !== null && campaign.slots_remaining < 10 && (
              <span className="ml-2 text-xs text-rose-accent font-mono">
                ({campaign.slots_remaining} left)
              </span>
            )}
          </p>
          <p className="text-xs text-lavender truncate">
            {campaign.threshold} {campaign.engagement_type}
          </p>
        </div>

        {/* Discount */}
        <span className="hidden sm:block font-mono font-bold text-gold text-sm tabular-nums whitespace-nowrap">
          {formatDiscount(campaign.discount_type, campaign.discount_value)}
        </span>

        {/* Expires */}
        <span className={`hidden md:block font-mono text-xs tabular-nums whitespace-nowrap ${isUrgent ? 'text-rose-accent' : 'text-lavender'}`}>
          {daysLeft > 0 ? `${daysLeft}d` : 'Today'}
        </span>

        {/* Arrow */}
        <span className="text-gold font-mono text-sm opacity-0 group-hover:opacity-100 transition-opacity">
          →
        </span>
      </div>
    </Link>
  );
}
```

- [ ] **Step 2: Verify TypeScript compiles**

```bash
cd /Users/0xprinc/Desktop/marketmoney/frontend && npm run lint
```

- [ ] **Step 3: Commit**

```bash
cd /Users/0xprinc/Desktop/marketmoney
git add frontend/src/components/CampaignCard.tsx
git commit -m "feat: rebuild CampaignCard as frosted glass row"
```

---

## Task 10: Rebuild Marketplace page

**Files:**
- Rewrite: `frontend/src/pages/Marketplace.tsx`
- Delete: `frontend/src/hooks/useScrollReveal.ts`

- [ ] **Step 1: Rewrite Marketplace.tsx**

```tsx
import { useEffect, useState } from 'react';
import { Link } from 'react-router-dom';
import { listCampaigns } from '../api/marketplace';
import { CampaignCard } from '../components/CampaignCard';
import { ScrollVideo } from '../components/ScrollVideo';
import { StoryChapter } from '../components/StoryChapter';
import { FloatingIcons } from '../components/FloatingIcons';
import { Navbar } from '../components/layout/Navbar';
import { Footer } from '../components/layout/Footer';
import { useScrollProgress } from '../hooks/useScrollProgress';
import type { MarketplaceCampaign } from '../types';

export function Marketplace() {
  const [campaigns, setCampaigns] = useState<MarketplaceCampaign[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState('');
  const progress = useScrollProgress();

  useEffect(() => {
    listCampaigns()
      .then(setCampaigns)
      .catch(() => setError('Failed to load campaigns'))
      .finally(() => setLoading(false));
  }, []);

  return (
    <div className="bg-bg-deep">
      {/* ── SCROLL VIDEO STORY SECTION ── */}
      <ScrollVideo progress={progress}>
        {/* Navbar inside the fixed overlay */}
        <Navbar inVideoOverlay />

        {/* Thin gold progress bar just below navbar */}
        <div className="absolute top-[57px] left-0 right-0 h-[2px] bg-white/5">
          <div
            className="h-full transition-all duration-75"
            style={{
              width: `${progress * 100}%`,
              background: 'linear-gradient(90deg, #f0c040, #c87898)',
            }}
          />
        </div>

        {/* Floating social icons (drifting in middle of screen) */}
        <FloatingIcons />

        {/* Chapter 1: The Seed */}
        <StoryChapter
          progress={progress}
          chapterIndex={0}
          label="Chapter 1 · The Seed"
          labelColor="text-gold"
          headline={<>A SaaS is<br /><em className="not-italic text-gold">planted.</em></>}
          body="A founder builds something real. Something that solves a genuine problem. But nobody knows it exists — yet."
        />

        {/* Chapter 2: The Gathering */}
        <StoryChapter
          progress={progress}
          chapterIndex={1}
          label="Chapter 2 · The Gathering"
          labelColor="text-rose-accent"
          headline={<>People<br /><em className="not-italic text-gold">discover</em> it.</>}
          body="Users like you find it. They try it. They believe in it. Now they want to tell the world."
        />

        {/* Chapter 3: The Water */}
        <StoryChapter
          progress={progress}
          chapterIndex={2}
          label="Chapter 3 · The Water"
          labelColor="text-star-white"
          headline={<>They post.<br />It <em className="not-italic text-gold">grows.</em></>}
          body="Share what you love on X. Hit the engagement goal. Get a real discount — automatically. That's MarketMoney."
          cta={
            <>
              <button
                className="btn-gold btn-lg"
                onClick={() => document.getElementById('campaigns')?.scrollIntoView({ behavior: 'smooth' })}
              >
                Browse campaigns →
              </button>
              <Link to="/login" className="btn-ghost-light btn-lg">
                Sign in
              </Link>
            </>
          }
        />

        {/* Scroll hint (visible at progress 0) */}
        <div
          className="absolute bottom-8 left-1/2 -translate-x-1/2 text-center pointer-events-none"
          style={{ opacity: Math.max(0, 1 - progress * 8) }}
        >
          <p className="text-text-muted/40 text-xs tracking-widest">↓ scroll to continue</p>
        </div>
      </ScrollVideo>

      {/* ── CAMPAIGNS SECTION (after scroll track, on frozen video) ── */}
      {/* This section is in normal document flow, appears after the 350vh scroll track */}
      <div
        id="campaigns"
        className="relative z-10 min-h-screen"
        style={{
          background: 'rgba(14,11,34,0.15)',
        }}
      >
        <div className="mx-auto max-w-4xl px-5 sm:px-8 py-16">

          {/* Section header */}
          <div className="flex items-baseline justify-between mb-3">
            <p className="label-overline text-rose-accent">Live campaigns</p>
            {!loading && (
              <p className="font-mono text-xs text-lavender">
                {campaigns.length} active
              </p>
            )}
          </div>

          {/* Column headers */}
          {!loading && campaigns.length > 0 && (
            <div className="grid grid-cols-[1.5rem_1fr_auto_auto_auto] sm:grid-cols-[1.5rem_2rem_1fr_auto_auto_auto] items-center gap-4 px-4 py-2 mb-1">
              <span className="label-overline">#</span>
              <span className="label-overline hidden sm:block" />
              <span className="label-overline">Product</span>
              <span className="label-overline hidden sm:block">Discount</span>
              <span className="label-overline hidden md:block">Expires</span>
              <span />
            </div>
          )}

          {/* Loading skeletons */}
          {loading && (
            <div className="space-y-2">
              {[...Array(6)].map((_, i) => (
                <div key={i} className="h-14 skeleton rounded-xl" />
              ))}
            </div>
          )}

          {/* Error */}
          {error && (
            <p className="text-center text-rose-accent py-12 text-sm">{error}</p>
          )}

          {/* Empty state */}
          {!loading && campaigns.length === 0 && !error && (
            <div className="text-center py-20">
              <p className="font-display italic text-star-white text-2xl">No campaigns live right now.</p>
              <p className="text-lavender text-sm mt-2">Check back soon.</p>
            </div>
          )}

          {/* Campaign list */}
          {!loading && campaigns.length > 0 && (
            <div>
              {campaigns.map((c, i) => (
                <CampaignCard key={c.id} campaign={c} index={i} />
              ))}
            </div>
          )}

          {/* Bottom CTA */}
          {!loading && campaigns.length > 0 && (
            <div className="text-center mt-12">
              <Link to="/login" className="btn-gold btn-lg">
                Connect X & claim a discount →
              </Link>
              <p className="text-lavender text-xs mt-3">Takes 30 seconds. No password needed.</p>
            </div>
          )}
        </div>
      </div>

      <Footer />
    </div>
  );
}
```

- [ ] **Step 2: Delete useScrollReveal.ts**

```bash
rm /Users/0xprinc/Desktop/marketmoney/frontend/src/hooks/useScrollReveal.ts
```

- [ ] **Step 3: Verify TypeScript compiles**

```bash
cd /Users/0xprinc/Desktop/marketmoney/frontend && npm run lint
```

Expected: errors from pages that still import `useScrollReveal` — those are fixed in Task 11.

- [ ] **Step 4: Commit**

```bash
cd /Users/0xprinc/Desktop/marketmoney
git add frontend/src/pages/Marketplace.tsx
git rm frontend/src/hooks/useScrollReveal.ts
git commit -m "feat: rebuild Marketplace with scroll-driven video storytelling"
```

---

## Task 11: Update App.tsx and all remaining pages

**Files:**
- Modify: `frontend/src/App.tsx`
- Update palette: `frontend/src/pages/CampaignDetail.tsx`
- Update palette: `frontend/src/pages/Login.tsx`
- Update palette: `frontend/src/pages/Dashboard.tsx`
- Update palette: `frontend/src/pages/ProductNew.tsx`
- Update palette: `frontend/src/pages/CampaignNew.tsx`
- Update palette: `frontend/src/pages/CampaignManage.tsx`
- Update palette: `frontend/src/pages/OwnerLogin.tsx`

- [ ] **Step 1: Update App.tsx — remove Ticker, add Footer to non-Marketplace routes**

```tsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { AuthProvider } from './contexts/AuthContext';
import { Navbar } from './components/layout/Navbar';
import { Footer } from './components/layout/Footer';
import { RequireAuth } from './components/ProtectedRoute';

import { Marketplace } from './pages/Marketplace';
import { CampaignDetail } from './pages/CampaignDetail';
import { AuthCallback } from './pages/AuthCallback';
import { VerifyMagicLink } from './pages/VerifyMagicLink';
import { Login } from './pages/Login';
import { Dashboard } from './pages/Dashboard';
import { ProductNew } from './pages/ProductNew';
import { CampaignNew } from './pages/CampaignNew';
import { CampaignManage } from './pages/CampaignManage';

/** Routes that use the standard layout (navbar + footer, no scroll video) */
function StandardLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="min-h-screen bg-bg-deep text-star-white flex flex-col">
      <Navbar />
      <main className="flex-1">{children}</main>
      <Footer />
    </div>
  );
}

export default function App() {
  return (
    <BrowserRouter>
      <AuthProvider>
        <Routes>
          {/* Marketplace manages its own layout (scroll video) */}
          <Route path="/" element={<Marketplace />} />

          {/* All other routes use StandardLayout */}
          <Route path="/campaign/:id" element={<StandardLayout><CampaignDetail /></StandardLayout>} />
          <Route path="/auth/callback" element={<StandardLayout><AuthCallback /></StandardLayout>} />
          <Route path="/verify" element={<StandardLayout><VerifyMagicLink /></StandardLayout>} />
          <Route path="/login" element={<StandardLayout><Login /></StandardLayout>} />

          <Route path="/dashboard" element={
            <RequireAuth>
              <StandardLayout><Dashboard /></StandardLayout>
            </RequireAuth>
          } />
          <Route path="/products/new" element={
            <RequireAuth>
              <StandardLayout><ProductNew /></StandardLayout>
            </RequireAuth>
          } />
          <Route path="/campaigns/new" element={
            <RequireAuth>
              <StandardLayout><CampaignNew /></StandardLayout>
            </RequireAuth>
          } />
          <Route path="/campaigns/:id" element={
            <RequireAuth>
              <StandardLayout><CampaignManage /></StandardLayout>
            </RequireAuth>
          } />

          <Route path="/owner/*" element={
            <RequireAuth>
              <StandardLayout><Dashboard /></StandardLayout>
            </RequireAuth>
          } />
        </Routes>
      </AuthProvider>
    </BrowserRouter>
  );
}
```

- [ ] **Step 2: Global palette find-replace in all remaining pages**

For each of the following files, replace old class names with new equivalents. Run these sed commands:

```bash
cd /Users/0xprinc/Desktop/marketmoney/frontend/src

# Replace palette tokens across all page files
for f in pages/CampaignDetail.tsx pages/Login.tsx pages/Dashboard.tsx pages/ProductNew.tsx pages/CampaignNew.tsx pages/CampaignManage.tsx pages/OwnerLogin.tsx pages/VerifyMagicLink.tsx pages/AuthCallback.tsx; do
  # Background colors
  sed -i '' 's/bg-ebony-100/bg-bg-violet/g; s/bg-ebony-200/bg-violet/g; s/bg-ebony/bg-bg-mid/g' "$f"
  # Text colors
  sed -i '' 's/text-cream-300/text-lavender/g; s/text-cream-200/text-text-muted/g; s/text-cream/text-star-white/g' "$f"
  # Borders
  sed -i '' 's/border-wire-strong/border-lavender\/30/g; s/border-wire/border-lavender\/15/g' "$f"
  # Lime accent → gold
  sed -i '' 's/text-lime/text-gold/g; s/bg-lime/bg-gold/g; s/border-lime/border-gold/g'  "$f"
  # Button variants
  sed -i '' 's/btn-primary/btn-gold/g; s/btn-ghost/btn-ghost-light/g; s/btn-outline-lime/btn-outline-rose/g' "$f"
  # Surface
  sed -i '' 's/className="surface"/className="glass"/g'  "$f"
  # Remove useScrollReveal imports and calls
  sed -i '' '/useScrollReveal/d' "$f"
done
```

- [ ] **Step 3: Verify TypeScript compiles with zero errors**

```bash
cd /Users/0xprinc/Desktop/marketmoney/frontend && npm run lint
```

Expected: no errors. If there are residual references to old classes, fix them manually in the specific file (they won't cause TS errors, only visual issues).

- [ ] **Step 4: Run dev server and do visual check**

```bash
cd /Users/0xprinc/Desktop/marketmoney/frontend && npm run dev
```

Open http://localhost:5173. Verify:
- Landing page: full-bleed video plays frame-by-frame as you scroll down; story text fades between chapters; campaigns appear as glass cards below
- `/login`: solid `#0e0b22` background, gold CTA, lavender labels
- `/dashboard`: same solid background, no lime colors visible

- [ ] **Step 5: Commit**

```bash
cd /Users/0xprinc/Desktop/marketmoney
git add frontend/src/App.tsx frontend/src/pages/
git commit -m "feat: complete frontend rebuild — palette applied to all pages, StandardLayout wired"
```

---

## Task 12: Final build verification

- [ ] **Step 1: Production build**

```bash
cd /Users/0xprinc/Desktop/marketmoney/frontend && npm run build
```

Expected: build succeeds with no TypeScript errors. Note any warnings about large video assets — these are expected.

- [ ] **Step 2: Preview production build**

```bash
cd /Users/0xprinc/Desktop/marketmoney/frontend && npm run preview
```

Open http://localhost:4173. Verify scroll video works in the production bundle (video files served from `/public`).

- [ ] **Step 3: Commit**

```bash
cd /Users/0xprinc/Desktop/marketmoney
git add -A
git commit -m "feat: frontend redesign complete — scroll video, aa.png palette, glass campaigns"
```

---

## Self-Review

**Spec coverage check:**

| Spec requirement | Covered by |
|---|---|
| New aa.png color palette | Tasks 1, 2 |
| v1.mp4 + v2.mp4 full-bleed background | Tasks 1, 4 |
| Scroll-driven currentTime (approach A) | Task 4 (ScrollVideo) |
| Inward radial gradient mask | Task 2 (CSS utility), Task 4 |
| Top/bottom feather gradients | Task 2 (CSS utility), Task 4 |
| Frame-by-frame on scroll, reverse on scroll up | Task 3 (scrollUtils), Task 4 |
| v1 → v2 crossfade at 50% progress | Task 4 (opacity transition) |
| Story chapters 1–3 with fade in/out | Tasks 5, 10 |
| Chapter CTAs in chapter 3 | Task 10 |
| Gold progress bar below navbar | Task 10 |
| Floating social icon pills | Task 6 |
| Transparent frosted glass navbar | Task 7 |
| Minimal solid footer | Task 7 |
| Glass campaign rows with backdrop-filter | Task 9 |
| Campaigns section after scroll track | Task 10 |
| All other pages palette-updated | Task 11 |
| App.tsx Ticker removed | Task 11 |
| StandardLayout for non-Marketplace routes | Task 11 |
| TypeScript clean build | Tasks 3, 5, 7, 8, 9, 10, 11, 12 |

**No placeholders found.** All code is complete.

**Type consistency check:** `getChapterOpacity`, `getV1Time`, `getV2Time`, `getStoryProgress` defined in Task 3 and used correctly in Tasks 4, 5, 10. `STORY_VH` defined in Task 3, imported in Task 4. `Navbar` accepts `inVideoOverlay?: boolean` defined in Task 7, used with `inVideoOverlay` prop in Task 10. `FloatingIcons` has no props — used without props in Task 10. All consistent.
