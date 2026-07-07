# Constra Website Redesign — Split into 2 Paste-Ready Batches

Paste **BATCH 1** into OpenCode first, let it finish and apply the changes, check the site loads correctly, then paste **BATCH 2** as a follow-up message in the same session (so it still has context of what it just did).

---
---

# 🟠 BATCH 1 — Paste this first
### (Colors, typography, buttons, futuristic base effects)

## CONTEXT

This is a Bootstrap-based construction company website ("Constra"). It currently uses default/template styling: a single flat orange for every button, inconsistent spacing, and plain lorem-ipsum text in places. I want a full visual redesign applied across the whole site (every page/section that shares this template), not just the homepage.

Do not change the HTML structure, page routes, or JavaScript functionality unless required to add the effects below. Focus on CSS (and light HTML class additions).

## 1. COLOR PALETTE

Replace the current single-orange scheme with this layered palette. Define these as CSS custom properties at the top of the stylesheet so they're used consistently everywhere:

```css
:root {
  --color-navy-deep: #0B1929;     /* darkest background / footer */
  --color-navy: #14263D;          /* header, dark section backgrounds */
  --color-navy-light: #1E3A5F;    /* hover states on dark sections */
  --color-amber: #E8A33D;         /* primary accent — replaces orange */
  --color-amber-dark: #C9821F;    /* button gradients, hover */
  --color-cyan-glow: #4FD1C5;     /* futuristic secondary accent — used for glows, lines, hover states */
  --color-rust: #C7401A;          /* used sparingly for urgent CTAs / badges only */
  --color-concrete: #F4F2EE;      /* off-white section background instead of pure white */
  --color-steel: #6B7789;         /* muted body text on light backgrounds */
  --color-charcoal: #22262B;      /* main body text */
  --color-white: #FFFFFF;
}
```

Rules:
- Alternate section backgrounds between `--color-concrete` and `--color-navy-deep` to create rhythm as the user scrolls.
- Replace **every** instance of the current flat orange/red on buttons, underlines, and links with the amber/cyan/rust combo above.
- Use `--color-rust` only for one or two high-priority CTAs per page (e.g. "Request Quote").
- Use `--color-cyan-glow` as a secondary futuristic highlight — thin accent lines, hover glows, and the scroll-progress bar in Section 3 below. It should feel like a "tech" counterpoint to the warm amber, not compete with it.
- Icons currently flat amber/yellow should get a subtle gradient fill from `--color-amber` to `--color-amber-dark`.

## 2. TYPOGRAPHY & HEADINGS

```css
h1 {
  font-family: 'Oswald', 'Archivo Black', sans-serif;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: var(--color-white);
  position: relative;
  line-height: 1.15;
}

h1 .highlight {
  color: var(--color-amber);
  font-style: normal;
}

h2, h3.section-title {
  font-family: 'Oswald', sans-serif;
  font-weight: 600;
  text-transform: uppercase;
  color: var(--color-navy-deep);
  position: relative;
  padding-bottom: 12px;
}

h2::after, h3.section-title::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 60px;
  height: 3px;
  background: linear-gradient(90deg, var(--color-amber), var(--color-cyan-glow));
  border-radius: 2px;
}

.eyebrow-label {
  color: var(--color-amber-dark);
  font-weight: 600;
  letter-spacing: 3px;
  font-size: 0.85rem;
}
```

Action: In the hero ("17 Years of Excellence in Construction Industry"), wrap the key phrase (e.g. "Construction Industry") in `<span class="highlight">`.

## 3. BUTTONS — pill/cylindrical shape with glow

```css
.btn-primary {
  background: linear-gradient(135deg, var(--color-amber), var(--color-amber-dark));
  color: var(--color-navy-deep);
  border: none;
  border-radius: 50px;
  padding: 14px 36px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 1px;
  box-shadow: 0 4px 14px rgba(232, 163, 61, 0.35);
  transition: all 0.3s ease;
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 24px rgba(232, 163, 61, 0.6), 0 0 20px rgba(232, 163, 61, 0.4);
}

.btn-outline {
  background: transparent;
  border: 2px solid var(--color-white);
  color: var(--color-white);
  border-radius: 50px;
  padding: 12px 34px;
  font-weight: 700;
  text-transform: uppercase;
  transition: all 0.3s ease;
}

.btn-outline:hover {
  background: var(--color-white);
  color: var(--color-navy-deep);
  box-shadow: 0 0 20px rgba(255, 255, 255, 0.3);
}
```

Apply `.btn-primary` to: "Our Services", "Request Quote", "See All Posts", "View All Projects". Apply `.btn-outline` to "Contact Now".

## 4. FUTURISTIC BASE EFFECTS (new)

Add these site-wide touches so the whole thing feels more modern/tech-forward rather than a static template:

**a) Glassmorphism header on scroll** — the nav bar should turn semi-transparent with a blur when the user scrolls down:
```css
.navbar {
  transition: all 0.3s ease;
}
.navbar.scrolled {
  background: rgba(11, 25, 41, 0.75) !important;
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  box-shadow: 0 4px 20px rgba(0,0,0,0.2);
}
```
Add a small JS scroll listener that toggles the `.scrolled` class on `.navbar` after `window.scrollY > 50`.

**b) Scroll progress bar** — a thin glowing line at the very top of the page that fills left-to-right as the user scrolls, using `--color-cyan-glow`:
```css
#scroll-progress {
  position: fixed;
  top: 0; left: 0;
  height: 3px;
  background: linear-gradient(90deg, var(--color-amber), var(--color-cyan-glow));
  box-shadow: 0 0 10px var(--color-cyan-glow);
  z-index: 9999;
  width: 0%;
}
```
JS: update `#scroll-progress` width based on `(scrollTop / (scrollHeight - clientHeight)) * 100`.

**c) Subtle animated grid/blueprint overlay in the hero section** — construction sites use blueprints, so add a faint moving grid pattern behind the hero text for a technical feel:
```css
.hero {
  position: relative;
  overflow: hidden;
}
.hero::before {
  content: '';
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(79, 209, 197, 0.06) 1px, transparent 1px),
    linear-gradient(90deg, rgba(79, 209, 197, 0.06) 1px, transparent 1px);
  background-size: 40px 40px;
  animation: gridPan 20s linear infinite;
  pointer-events: none;
}
@keyframes gridPan {
  from { background-position: 0 0; }
  to { background-position: 40px 40px; }
}
```

**d) Scroll-reveal fade-up animation** for every major section/card, so content animates into view instead of appearing statically:
```css
.reveal {
  opacity: 0;
  transform: translateY(30px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}
.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}
```
Use an `IntersectionObserver` in JS to add `.visible` to any `.reveal` element when it enters the viewport. Apply `.reveal` class to section headings, service boxes, stat boxes, and gallery items.

Confirm this batch works and the site loads correctly before I send the next batch (cards, gallery, and copy replacement).

---
---

# 🔵 BATCH 2 — Paste this second, after Batch 1 is applied and confirmed working
### (Cards, project gallery, copy replacement, final spacing rules)

## 5. CARD LAYOUT & SPACING

```css
.card, .service-box, .stat-box {
  background: var(--color-white);
  border-radius: 16px;
  padding: 32px 28px;
  box-shadow: 0 10px 40px rgba(11, 25, 41, 0.08);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  margin-bottom: 24px;
}

.card:hover, .service-box:hover {
  transform: translateY(-6px);
  box-shadow: 0 20px 50px rgba(11, 25, 41, 0.15), 0 0 0 1px rgba(79, 209, 197, 0.15);
}
```

Grid spacing: any `.row` containing these cards should use a gutter of `32px` (Bootstrap: `g-4`, or custom `gap: 32px`) — no cards touching edges. On the stats bar (1482 Total Projects, 535 Staff Members, etc.), add a subtle vertical divider between stats: `border-right: 1px solid rgba(255,255,255,0.15)`, and make each number count up from 0 on scroll-into-view (simple JS increment over ~1.5s) instead of appearing static — this is a small futuristic touch that reads as "live data."

## 6. PROJECT GALLERY — professional grid with hover reveal

```css
.gallery-item {
  position: relative;
  overflow: hidden;
  border-radius: 12px;
  aspect-ratio: 4 / 3;
}

.gallery-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s ease;
}

.gallery-item::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(to top, rgba(11,25,41,0.85) 0%, rgba(11,25,41,0.1) 60%, transparent 100%);
  opacity: 0;
  transition: opacity 0.4s ease;
}

.gallery-item::after {
  content: '';
  position: absolute;
  inset: 0;
  border: 1px solid var(--color-cyan-glow);
  opacity: 0;
  transform: scale(1.03);
  transition: all 0.4s ease;
  pointer-events: none;
}

.gallery-item .gallery-caption {
  position: absolute;
  bottom: -20px;
  left: 20px;
  right: 20px;
  color: var(--color-white);
  opacity: 0;
  transform: translateY(10px);
  transition: all 0.4s ease 0.1s;
}

.gallery-item:hover img {
  transform: scale(1.08);
}

.gallery-item:hover::before {
  opacity: 1;
}

.gallery-item:hover::after {
  opacity: 1;
  transform: scale(1);
}

.gallery-item:hover .gallery-caption {
  opacity: 1;
  transform: translateY(0);
  bottom: 20px;
}
```

Result on hover: the photo slowly zooms, a dark gradient rises from the bottom, a thin glowing cyan border frames the image, and the project title/category slides up into view. Ensure all gallery images use the same 4:3 aspect ratio so the grid never looks mismatched (fix the current uneven sizing in the portfolio filter section).

For "Happy Clients" logos: default `filter: grayscale(100%); opacity: 0.6;`, hover `filter: grayscale(0%); opacity: 1;`, `transition: 0.3s ease`.

## 7. COPY REPLACEMENT (remove placeholder/lorem ipsum text)

**Testimonial** (currently "Question ran over her cheek When she reached the first hills of the Italic Mountains...") → replace with:
> "Constra delivered our facility three weeks ahead of schedule without cutting a single corner on safety or quality. Their project managers communicated clearly at every stage, and the finished build exceeded what we specified."

**"We Deliver Landmark Projects" paragraph** (currently "We are rethoric question ran over her cheek...") → replace with:
> "For over 17 years, Constra has partnered with commercial, government, and residential clients to deliver builds that stand the test of time. From groundwork to final walkthrough, our teams combine licensed expertise with a safety-first process — so every project we hand over is one we're proud to put our name on."

**"Our Values" intro** (currently "Minim Austin 3 wolf moon scenester aesthetic...") → replace with:
> "Everything we build rests on four commitments: uncompromising safety standards, transparent communication, skilled craftsmanship, and delivering on the timeline we promise."

**Service box descriptions** (currently six repeats of "Lorem ipsum dolor sit amet consectetur adipiscing elit Integer adipiscing erat") → replace each with a unique line:
- Home Construction: "Custom-built homes engineered for durability, energy efficiency, and long-term value."
- Exterior Design: "Facades and finishes that balance architectural character with weather-resistant materials."
- Building Remodels: "Structural upgrades and modernizations completed with minimal disruption to your operations."
- Renovation: "Full-scale renovations that respect your existing structure while bringing it up to current code."
- Interior Design: "Functional, code-compliant interior layouts tailored to how the space will actually be used."
- Safety Management: "OSHA-aligned site protocols and on-site safety officers on every active project."

**About Us footer blurb** (currently "Lorem ipsum dolor sit amet, consectetur adipisicing elit...") → replace with:
> "Constra has spent 17 years building commercial, government, and residential projects across the region — on time, on budget, and built to last."

## 8. GLOBAL SPACING & FINAL CHECK

- Section padding: `100px 0` for major sections, `60px 0` for sub-sections.
- Any icon+text row (e.g. "We've Reputation for Excellence") should use `gap: 16px` and vertical center alignment.
- Standardize border-radius to either `12px` (cards/images) or `50px` (buttons/pills) — no mixing sharp and rounded corners at random.
- Do a final pass and confirm no old orange/red color values remain anywhere in the CSS — everything should route through the `:root` variables from Batch 1.
- Confirm the scroll-reveal, scroll-progress bar, and gallery hover effects all work together without conflicting transitions or z-index issues.
