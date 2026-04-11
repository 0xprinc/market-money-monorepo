# haveperks Landing Page Copy Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace all Juice agency template text across the JuiceHome landing page with haveperks brand copy, reframing the experience around users discovering SaaS tools and earning perks.

**Architecture:** Pure text/copy changes across 7 component files. No logic changes except removing the Orlando clock from Hero (replaced with static text) and replacing both SVG wordmarks with styled text elements. No new files created.

**Tech Stack:** React 18, TypeScript, TailwindCSS v3, inline styles where Tailwind classes are insufficient.

**Spec:** `docs/superpowers/specs/2026-04-11-haveperks-copy-design.md`

---

## File Map

| File | What changes |
|---|---|
| `frontend/src/components/juice/Header.tsx` | Remove banner div entirely; update nav links + social links |
| `frontend/src/components/juice/Hero.tsx` | Replace `JuiceWordmark` SVG with styled text; update tagline, mono descriptor, bottom-left/right labels; remove clock state + effect |
| `frontend/src/components/juice/AboutSection.tsx` | Update animated quote, body paragraph, CTA link text |
| `frontend/src/components/juice/WorkSection.tsx` | Update section heading; update 5 card titles + alt text + cursor text; update CTA |
| `frontend/src/components/juice/CapabilitiesSection.tsx` | Update eyebrow, heading, 3 column headings, all list items |
| `frontend/src/components/juice/LatestSection.tsx` | Update section heading, CTA, replace `POSTS` array |
| `frontend/src/components/juice/Footer.tsx` | Replace `FooterWordmark` SVG with styled text; update tagline, CTA, nav, social, contact, bottom bar |

---

## Task 1: Header — remove banner, update nav + socials

**Files:**
- Modify: `frontend/src/components/juice/Header.tsx`

- [ ] **Step 1: Remove the announcement banner**

In `Header.tsx`, delete the entire `header-banner-wrapper` block (the `<div>` and inner `<a>` that renders "We rebranded with purpose. Read the story"). It sits just before the `<header>` element in the JSX return.

Replace this block:
```tsx
{/* Top announcement banner */}
<div className="header-banner-wrapper z-[301] fixed left-1/2 transform -translate-x-1/2 pt-[1.9rem] flex items-center justify-center w-max">
  <a
    href="#"
    target="_blank"
    className="header-banner relative flex items-center gap-2 px-5 pt-[9px] pb-[8px] rounded-sm text-sm leading-none font-mono uppercase transition-all max-sm:hidden"
  >
    <p>We rebranded with purpose. Read the story</p>
    <svg className="custom-width w-3 h-3 object-contain" viewBox="0 0 12 12" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path d="M1 11L11 1M11 1H3M11 1V9" stroke="currentColor" strokeWidth="1.5" />
    </svg>
  </a>
</div>
```

With nothing (delete it entirely).

- [ ] **Step 2: Update slide menu nav links**

Inside the `<div id="slideMenu">` → `<nav>`, replace the five `<a>` tags:
```tsx
<nav className="flex flex-col gap-4 relative z-[101]">
  <a href="/" className="text-h1 uppercase">Home</a>
  <a href="/how-it-works" className="text-h1 uppercase">How It Works</a>
  <a href="/marketplace" className="text-h1 uppercase">Browse Campaigns</a>
  <a href="/owner/login" className="text-h1 uppercase">For Owners</a>
  <a href="/login" className="text-h1 uppercase">Sign In</a>
</nav>
```

- [ ] **Step 3: Update slide menu social links**

Replace the social links `<div>` at the bottom of the slide menu:
```tsx
<div className="flex gap-6 mt-8">
  <a href="#" target="_blank" className="text-xs font-mono uppercase">Twitter (X)</a>
  <a href="#" target="_blank" className="text-xs font-mono uppercase">Instagram</a>
  <a href="#" target="_blank" className="text-xs font-mono uppercase">LinkedIn</a>
</div>
```

- [ ] **Step 4: Verify**

```bash
grep -n "rebranded\|JUICE\|agencyjuice\|agency_juice\|juiceagency\|About\|Work\|Journal\|Contact" frontend/src/components/juice/Header.tsx
```
Expected: no matches.

- [ ] **Step 5: Commit**

```bash
git add frontend/src/components/juice/Header.tsx
git commit -m "feat: update Header with haveperks nav and remove announcement banner"
```

---

## Task 2: Hero — replace wordmark, update copy, remove clock

**Files:**
- Modify: `frontend/src/components/juice/Hero.tsx`

- [ ] **Step 1: Remove the `JuiceWordmark` SVG component and replace with styled text**

Delete the entire `JuiceWordmark` const (lines 8–24, the SVG component). Then in the JSX, replace `<JuiceWordmark />` with:

```tsx
<div className="mt-4 mb-12 w-full text-center">
  <span style={{
    fontFamily: '"Fraunces", Georgia, serif',
    fontWeight: 900,
    fontStyle: 'italic',
    fontSize: 'clamp(3.5rem, 10vw, 9rem)',
    letterSpacing: '-0.03em',
    color: 'currentColor',
    lineHeight: 1,
  }}>
    haveperks
  </span>
</div>
```

- [ ] **Step 2: Remove the clock state and effect**

Delete these lines at the top of the `Hero` component:

```tsx
const [time, setTime] = useState('');
```

And delete the entire clock `useEffect`:
```tsx
useEffect(() => {
  const fmt = new Intl.DateTimeFormat('en-US', {
    timeZone: 'America/New_York',
    hour: '2-digit',
    minute: '2-digit',
    second: '2-digit',
    hour12: false,
  });
  const tick = () => setTime(fmt.format(new Date()).replace(',', ''));
  tick();
  const id = setInterval(tick, 1000);
  return () => clearInterval(id);
}, []);
```

- [ ] **Step 3: Update the h1 tagline**

Replace:
```tsx
<h1 className="text-h4 uppercase mb-6 max-md:mb-4 max-sm:max-w-64">
  The creative agency that loves to show off a thing or two.
</h1>
<div className="text-h4 uppercase max-sm:max-w-56">
  starting with your brand.
</div>
```

With:
```tsx
<h1 className="text-h4 uppercase mb-6 max-md:mb-4 max-sm:max-w-64">
  Discover SaaS tools that are worth talking about.
</h1>
<div className="text-h4 uppercase max-sm:max-w-56">
  Share them on X. Earn real perks.
</div>
```

- [ ] **Step 4: Update the mono descriptor (top-right)**

Replace:
```tsx
<div className="col-start-11 col-span-2 font-mono text-xs uppercase text-right max-lg:col-start-10 max-lg:col-span-3 max-md:hidden">
  Impactful digital experiences for ambitious brands
</div>
```

With:
```tsx
<div className="col-start-11 col-span-2 font-mono text-xs uppercase text-right max-lg:col-start-10 max-lg:col-span-3 max-md:hidden">
  Perks for people who love great software
</div>
```

- [ ] **Step 5: Update the bottom-left and bottom-right mono labels**

Replace:
```tsx
<div className="w-full flex justify-between mt-auto pb-10 font-mono text-xs uppercase max-sm:pb-4">
  <div>PHONE :<br />407-99-JUICE</div>
  <div className="text-right">
    ORLANDO :<br />
    <span id="orlando">{time || '00:00:00'}</span>
  </div>
</div>
```

With:
```tsx
<div className="w-full flex justify-between mt-auto pb-10 font-mono text-xs uppercase max-sm:pb-4">
  <div>X (TWITTER) :<br />@haveperks</div>
  <div className="text-right">
    LIVE CAMPAIGNS :<br />
    <span>24</span>
  </div>
</div>
```

- [ ] **Step 6: Remove unused `useState` import if `time` was the only state**

Check if `useState` is still used in Hero (it is not after removing `time`). Update the import:

```tsx
import { useEffect, useRef } from 'react';
```

*(Remove `useState` from the import.)*

- [ ] **Step 7: Verify**

```bash
grep -n "JUICE\|PHONE\|ORLANDO\|407\|agency\|brand\|useState\|time\b" frontend/src/components/juice/Hero.tsx
```
Expected: no matches for the old copy. `useState` should not appear.

- [ ] **Step 8: Commit**

```bash
git add frontend/src/components/juice/Hero.tsx
git commit -m "feat: replace Hero wordmark and copy with haveperks brand"
```

---

## Task 3: About Section — update quote, body, CTA

**Files:**
- Modify: `frontend/src/components/juice/AboutSection.tsx`

- [ ] **Step 1: Update the animated quote**

Replace the text content of the `<AnimatedText>` component:
```tsx
<AnimatedText
  className="text-center font-light max-w-[50rem] mb-24 max-md:mb-12 max-sm:text-h3 max-sm:font-light"
>
  We connect curious people to SaaS tools they'll love — and reward them for spreading the word.
</AnimatedText>
```

- [ ] **Step 2: Update the body paragraph**

Replace:
```tsx
<p className="mb-12 max-md:mb-8">
  Juice is where strategy, design, and technology come together to build
  brands people believe in — and empower them to grow with purpose.
</p>
```

With:
```tsx
<p className="mb-12 max-md:mb-8">
  haveperks is where software discovery meets real rewards. Browse campaigns from SaaS founders,
  share your honest take on X, and when your post hits its engagement goal — a unique discount code is yours.
</p>
```

- [ ] **Step 3: Update the CTA link**

Replace:
```tsx
<a
  href="/about"
  className="text-[0.88rem] font-mono leading-none uppercase inline-flex items-center justify-center py-3 rounded-sm transition-all duration-300 px-0 text-current link-underline"
>
  <span className="pt-[1px]">More about Juice</span>
  <ArrowIcon />
</a>
```

With:
```tsx
<a
  href="/about"
  className="text-[0.88rem] font-mono leading-none uppercase inline-flex items-center justify-center py-3 rounded-sm transition-all duration-300 px-0 text-current link-underline"
>
  <span className="pt-[1px]">How it works</span>
  <ArrowIcon />
</a>
```

- [ ] **Step 4: Verify**

```bash
grep -n "Juice\|agency\|ambitious brands\|drive momentum\|show off" frontend/src/components/juice/AboutSection.tsx
```
Expected: no matches.

- [ ] **Step 5: Commit**

```bash
git add frontend/src/components/juice/AboutSection.tsx
git commit -m "feat: update About section with haveperks copy"
```

---

## Task 4: Work Section — how it works steps

**Files:**
- Modify: `frontend/src/components/juice/WorkSection.tsx`

- [ ] **Step 1: Update the section heading**

Replace:
```tsx
<h2
  data-animated-text
  className="text-h3 font-light self-start max-w-[44rem] mb-24 max-md:mb-10 max-sm:text-h4 max-sm:font-light"
  style={{ opacity: 0 }}
>
  Featured work where design drives clarity and brand growth.
</h2>
```

With:
```tsx
<h2
  data-animated-text
  className="text-h3 font-light self-start max-w-[44rem] mb-24 max-md:mb-10 max-sm:text-h4 max-sm:font-light"
  style={{ opacity: 0 }}
>
  Here's how it works. Simple, rewarding, and built for you.
</h2>
```

- [ ] **Step 2: Update card 1 (was Upwork Cookbook)**

Replace the entire card 1 `<a>` block:
```tsx
<a href="#" className="block relative">
  <article className="group">
    <div className="absolute inset-0 z-10" data-custom-cursor data-custom-cursor-text="see step" />
    <figure className="mb-4 relative overflow-hidden">
      <VideoPlayer
        src="https://player.vimeo.com/progressive_redirect/playback/1072565090/rendition/1080p/file.mp4?loc=external&signature=726100fe3d58ae15bb8cc3ea7c9384943ff5569da9b212b0b2688fb903862773"
        aspectRatio="16/9"
      />
    </figure>
    <h3 className="text-h4 uppercase mb-3 max-sm:text-h5 max-sm:font-light">Browse the Marketplace</h3>
  </article>
</a>
```

- [ ] **Step 3: Update card 2 (was Formula 1 Las Vegas)**

```tsx
<a href="#" className="block" data-custom-cursor data-custom-cursor-text="see step">
  <article className="group">
    <figure className="mb-4 relative overflow-hidden">
      <img src="/_astro/Project-f1.webp" alt="Find a SaaS campaign on haveperks" className="w-full h-full" loading="lazy" />
    </figure>
    <h3 className="text-h4 uppercase mb-3 max-sm:text-h5 max-sm:font-light">Find a Campaign You Like</h3>
  </article>
</a>
```

- [ ] **Step 4: Update card 3 (was Raised)**

```tsx
<a href="#" className="block" data-custom-cursor data-custom-cursor-text="see step">
  <article className="group">
    <figure className="mb-4 relative overflow-hidden">
      <img src="/_astro/raised-v2.webp" alt="Connect your X account to haveperks" className="w-full h-full" loading="lazy" />
    </figure>
    <h3 className="text-h4 uppercase mb-3 max-sm:text-h5 max-sm:font-light">Connect Your X Account</h3>
  </article>
</a>
```

- [ ] **Step 5: Update card 4 (was Harpie)**

```tsx
<a href="#" className="block" data-custom-cursor data-custom-cursor-text="see step">
  <article className="group">
    <figure className="mb-4 relative overflow-hidden">
      <img src="/_astro/Project-harpie.webp" alt="Post on X and hit your engagement goal" className="w-full h-full" loading="lazy" />
    </figure>
    <h3 className="text-h4 uppercase mb-3 max-sm:text-h5 max-sm:font-light">Post & Hit Your Engagement Goal</h3>
  </article>
</a>
```

- [ ] **Step 6: Update card 5 (was Nauwork)**

```tsx
<a href="#" className="block" data-custom-cursor data-custom-cursor-text="see step">
  <article className="group">
    <figure className="mb-4 relative overflow-hidden">
      <img src="/_astro/Project-nauwork.webp" alt="Claim your perk on haveperks" className="w-full h-full" loading="lazy" />
    </figure>
    <h3 className="text-h4 uppercase mb-3 max-sm:text-h5 max-sm:font-light">Claim Your Perk</h3>
  </article>
</a>
```

- [ ] **Step 7: Update the bottom CTA button**

Replace:
```tsx
<a
  href="/work"
  className="text-[0.88rem] font-mono leading-none uppercase inline-flex items-center justify-center py-3 rounded-sm transition-all duration-300 px-4 bg-brand-gray text-brand-black border border-brand-black hover:bg-transparent hover:text-current hover:border-current"
>
  <span className="pt-[1px]">See all work</span>
  <ArrowIcon />
</a>
```

With:
```tsx
<a
  href="/marketplace"
  className="text-[0.88rem] font-mono leading-none uppercase inline-flex items-center justify-center py-3 rounded-sm transition-all duration-300 px-4 bg-brand-gray text-brand-black border border-brand-black hover:bg-transparent hover:text-current hover:border-current"
>
  <span className="pt-[1px]">Start exploring</span>
  <ArrowIcon />
</a>
```

- [ ] **Step 8: Verify**

```bash
grep -n "Upwork\|Formula\|Harpie\|Nauwork\|Raised\|view project\|See all work\|Featured work" frontend/src/components/juice/WorkSection.tsx
```
Expected: no matches.

- [ ] **Step 9: Commit**

```bash
git add frontend/src/components/juice/WorkSection.tsx
git commit -m "feat: convert Work section to haveperks how-it-works steps"
```

---

## Task 5: Capabilities Section — for SaaS owners

**Files:**
- Modify: `frontend/src/components/juice/CapabilitiesSection.tsx`

- [ ] **Step 1: Update the eyebrow**

Replace:
```tsx
<h2 className="text-eyebrow col-start-2 col-span-3 max-w-48 max-md:self-start">CAPABILITIES</h2>
```

With:
```tsx
<h2 className="text-eyebrow col-start-2 col-span-3 max-w-48 max-md:self-start">FOR SAAS OWNERS</h2>
```

- [ ] **Step 2: Update the section heading**

Replace:
```tsx
<AnimatedText
  tag="h3"
  className="text-h2 uppercase max-w-96"
>
  An integrated team built to solve for tomorrow's challenges today.
</AnimatedText>
```

With:
```tsx
<AnimatedText
  tag="h3"
  className="text-h2 uppercase max-w-96"
>
  Everything you need to turn users into your best marketers.
</AnimatedText>
```

- [ ] **Step 3: Update column 01 (was Branding)**

Replace the column 01 block:
```tsx
<div className="col-span-3 col-start-2 flex flex-col justify-between max-md:flex-row max-md:items-start max-md:mb-16">
  <div>
    <p className="font-mono text-xs mb-6 max-md:mb-5">01</p>
    <h4 className="uppercase mb-3">Register Your SaaS</h4>
    <ul className="font-light mb-24 max-md:mb-10">
      <li><p>List Your Product</p></li>
      <li><p>Set Discount Type</p></li>
      <li><p>Define Eligibility Rules</p></li>
      <li><p>Instant Activation</p></li>
      <li><p>Free to List</p></li>
    </ul>
  </div>
  <JuiceSmallLogo />
</div>
```

- [ ] **Step 4: Update column 02 (was Web & Apps)**

Replace the column 02 block:
```tsx
<div className="col-span-3 col-start-5 flex flex-col justify-between max-md:flex-row max-md:items-start max-md:mb-16">
  <div>
    <p className="font-mono text-xs mb-6 max-md:mb-5">02</p>
    <h4 className="uppercase mb-3">Launch a Campaign</h4>
    <ul className="font-light mb-24 max-md:mb-10">
      <li><p>Set Engagement Goal</p></li>
      <li><p>Choose Metric (Likes / Retweets / Replies)</p></li>
      <li><p>Upload Coupon Codes via CSV</p></li>
      <li><p>Set Campaign Duration</p></li>
      <li><p>Auto-Pause When Codes Run Out</p></li>
    </ul>
  </div>
  <JuiceSmallLogo />
</div>
```

- [ ] **Step 5: Update column 03 (was Marketing)**

Replace the column 03 block:
```tsx
<div className="col-span-3 col-start-9 flex flex-col justify-between max-md:flex-row max-md:items-start">
  <div>
    <p className="font-mono text-xs mb-6 max-md:mb-5">03</p>
    <h4 className="uppercase mb-3">Watch It Spread</h4>
    <ul className="font-light mb-24 max-md:mb-0">
      <li><p>Live Redemption Tracking</p></li>
      <li><p>Viral Reach Dashboard</p></li>
      <li><p>Owner Email Alerts</p></li>
      <li><p>Pause or Resume Anytime</p></li>
      <li><p>Analytics per Campaign</p></li>
    </ul>
  </div>
  <JuiceSmallLogo />
</div>
```

- [ ] **Step 6: Verify**

```bash
grep -n "CAPABILITIES\|branding\|web & Apps\|marketing\|Go-To-Market\|UX/UI\|Content\|Paid Media\|integrated team\|tomorrow" frontend/src/components/juice/CapabilitiesSection.tsx
```
Expected: no matches.

- [ ] **Step 7: Commit**

```bash
git add frontend/src/components/juice/CapabilitiesSection.tsx
git commit -m "feat: update Capabilities section for SaaS owners"
```

---

## Task 6: Latest Section — live campaigns

**Files:**
- Modify: `frontend/src/components/juice/LatestSection.tsx`

- [ ] **Step 1: Replace the `POSTS` array**

At the top of the file, replace the entire `POSTS` constant:
```tsx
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

- [ ] **Step 2: Update the section heading**

Replace:
```tsx
<h2 className="text-h1 uppercase">Latest</h2>
```

With:
```tsx
<h2 className="text-h1 uppercase">Live Campaigns</h2>
```

- [ ] **Step 3: Update the CTA button**

Replace:
```tsx
<a
  href="/journal"
  className="text-[0.88rem] font-mono leading-none uppercase inline-flex items-center justify-center py-3 rounded-sm transition-all duration-300 px-4 border border-brand-black text-brand-black hover:bg-brand-black hover:text-brand-bone"
>
  <span className="pt-[1px]">All articles</span>
  <ArrowIcon />
</a>
```

With:
```tsx
<a
  href="/marketplace"
  className="text-[0.88rem] font-mono leading-none uppercase inline-flex items-center justify-center py-3 rounded-sm transition-all duration-300 px-4 border border-brand-black text-brand-black hover:bg-brand-black hover:text-brand-bone"
>
  <span className="pt-[1px]">Browse all campaigns</span>
  <ArrowIcon />
</a>
```

- [ ] **Step 4: Verify**

```bash
grep -n "Juice\|Repositioning\|Strategy\|B2B\|journal\|All articles\|Latest\"" frontend/src/components/juice/LatestSection.tsx
```
Expected: no matches.

- [ ] **Step 5: Commit**

```bash
git add frontend/src/components/juice/LatestSection.tsx
git commit -m "feat: convert Latest section to Live Campaigns for haveperks"
```

---

## Task 7: Footer — replace wordmark, update all copy

**Files:**
- Modify: `frontend/src/components/juice/Footer.tsx`

- [ ] **Step 1: Replace the `FooterWordmark` SVG with styled text**

Delete the entire `FooterWordmark` const (the big SVG component at the top of the file). Then replace `<FooterWordmark />` in the JSX with:

```tsx
<div className="mb-8">
  <span style={{
    fontFamily: '"Fraunces", Georgia, serif',
    fontWeight: 900,
    fontStyle: 'italic',
    fontSize: 'clamp(3rem, 10vw, 8rem)',
    letterSpacing: '-0.03em',
    color: '#FFFFEB',
    lineHeight: 1,
    display: 'block',
  }}>
    haveperks
  </span>
</div>
```

- [ ] **Step 2: Update the tagline**

Replace:
```tsx
<h3 className="text-h4 font-light max-w-lg max-lg:mb-8">
  Partner with a creative agency that's ambitious as you are.
</h3>
```

With:
```tsx
<h3 className="text-h4 font-light max-w-lg max-lg:mb-8">
  Discover tools you love. Earn perks you deserve.
</h3>
```

- [ ] **Step 3: Update the CTA button**

Replace:
```tsx
<a
  href="/contact"
  className="text-[0.88rem] font-mono leading-none uppercase inline-flex items-center justify-center py-3 rounded-sm transition-all duration-300 px-4 border border-brand-yellow text-brand-yellow hover:bg-brand-yellow hover:text-brand-black"
>
  <span className="pt-[1px]">contact</span>
</a>
```

With:
```tsx
<a
  href="/marketplace"
  className="text-[0.88rem] font-mono leading-none uppercase inline-flex items-center justify-center py-3 rounded-sm transition-all duration-300 px-4 border border-brand-yellow text-brand-yellow hover:bg-brand-yellow hover:text-brand-black"
>
  <span className="pt-[1px]">Start exploring</span>
</a>
```

- [ ] **Step 4: Update NAVIGATE links**

Replace the NAVIGATE `<nav>`:
```tsx
<nav className="flex flex-col gap-2 text-lg font-light">
  <a href="/">Homepage</a>
  <a href="/how-it-works">How It Works</a>
  <a href="/marketplace">Browse Campaigns</a>
  <a href="/owner/login">For Owners</a>
  <a href="/login">Sign In</a>
</nav>
```

- [ ] **Step 5: Update SOCIAL & STUFF links**

Replace the social `<nav>`:
```tsx
<nav className="flex flex-col gap-2 text-lg font-light">
  <a href="#" target="_blank">Twitter (X)</a>
  <a href="#" target="_blank">Instagram</a>
  <a href="#" target="_blank">LinkedIn</a>
</nav>
```

- [ ] **Step 6: Update CONTACT DEETS**

Replace the contact `<nav>`:
```tsx
<nav className="flex flex-col gap-2 text-lg font-light">
  <a href="mailto:hello@haveperks.com">hello@haveperks.com</a>
</nav>
```

Also update the `<h4>` label above it if it still says "CONTACT DEETS" — that's fine to keep as-is.

- [ ] **Step 7: Update the bottom bar**

Replace:
```tsx
<div className="w-full flex justify-between items-end text-xs pt-8 font-mono opacity-70 gap-4 max-[800px]:flex-col max-[800px]:items-start">
  <div className="flex items-center gap-4 flex-wrap max-[800px]:order-1">
    <span>© 2026 JUICE AGENCY.</span>
    <a href="/privacy">PRIVACY POLICY</a>
  </div>
  <div className="flex flex-col items-end gap-2 max-[800px]:items-start">
    <div>WE'RE GRITTY AF</div>
    <div>FLORIDA, ARGENTINA, GERMANY, POLAND, FRANCE</div>
  </div>
</div>
```

With:
```tsx
<div className="w-full flex justify-between items-end text-xs pt-8 font-mono opacity-70 gap-4 max-[800px]:flex-col max-[800px]:items-start">
  <div className="flex items-center gap-4 flex-wrap max-[800px]:order-1">
    <span>© 2026 HAVEPERKS.</span>
    <a href="/privacy">PRIVACY POLICY</a>
  </div>
  <div className="flex flex-col items-end gap-2 max-[800px]:items-start">
    <div>PERKS FOR REAL HUMANS.</div>
    <div>BUILT FOR THE SAAS GENERATION.</div>
  </div>
</div>
```

- [ ] **Step 8: Verify**

```bash
grep -n "JUICE\|Juice\|juice\|Partner with a creative\|contact\b\|WE'RE GRITTY\|FLORIDA\|agencyjuice\|dribbble\|behance\|newbiz\|407" frontend/src/components/juice/Footer.tsx
```
Expected: no matches.

- [ ] **Step 9: Commit**

```bash
git add frontend/src/components/juice/Footer.tsx
git commit -m "feat: update Footer with haveperks wordmark and copy"
```

---

## Final: Smoke test

- [ ] **Start the dev server and visually verify all sections**

```bash
cd frontend && npm run dev
```

Open `http://localhost:5173` and scroll through:
1. Header — no banner, nav shows haveperks links
2. Hero — "haveperks" wordmark, new tagline, no clock
3. About — new quote + body + CTA
4. Work — "Here's how it works" heading, 5 step cards
5. Capabilities — "FOR SAAS OWNERS", 3 new columns
6. Live Campaigns — 3 filler campaign rows
7. Footer — "haveperks" wordmark, new tagline, correct links + copyright

- [ ] **Final commit if any minor fixes were needed**

```bash
git add -p
git commit -m "fix: post-review copy corrections"
```
