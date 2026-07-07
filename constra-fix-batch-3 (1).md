# Constra Fix-It Prompt — Batch 3
### Paste this into OpenCode now, in the same session

## ISSUE 1 — Placeholder text was not replaced

The paragraph text under "We Deliver Landmark Projects" and "Our Values" is still the original lorem-ipsum-style filler ("We are rethoric question ran over her cheek...", "Minim Austin 3 wolf moon scenester aesthetic..."). This still needs to be replaced with real copy, and it also needs proper body-text styling since right now it's rendering as plain default browser text with no character.

**Apply this text styling globally to all paragraph copy** (not headings):

```css
p, .body-text {
  font-family: 'Inter', 'Segoe UI', sans-serif;
  font-size: 1.05rem;
  line-height: 1.75;
  color: var(--color-steel);
  font-weight: 400;
}

p strong, .body-text strong {
  color: var(--color-navy-deep);
  font-weight: 600;
}
```

**Now replace this specific text** (find and replace in the HTML, keep it inside the same tags/classes it's currently in):

Replace:
> "We are rethoric question ran over her cheek When she reached the first hills of the Italic Mountains, she had a last view back on the skyline of her hometown Bookmarksgrove, the headline of Alphabet Village and the subline of her own road, the Line Lane."

With:
> "For over 17 years, Constra has partnered with commercial, government, and residential clients to deliver builds that stand the test of time. From groundwork to final walkthrough, our teams combine licensed expertise with a **safety-first process** — so every project we hand over is one we're proud to put our name on."

Replace:
> "Minim Austin 3 wolf moon scenester aesthetic, umami odio pariatur bitters. Pop-up occaecat taxidermy street art, tattooed beard literally."

With:
> "Everything we build rests on four commitments: uncompromising safety standards, transparent communication, skilled craftsmanship, and delivering on the timeline we promise."

Replace (inside the Safety accordion panel):
> "Anim pariatur cliche reprehenderit, enim eiusmod high life accusamus terry richardson ad squid. 3 wolf moon officia aute, non cupidata"

With:
> "Every site follows OSHA-aligned protocols, daily safety briefings, and a zero-incident target enforced by a dedicated on-site safety officer."

Also write similarly short (1–2 sentence), real, specific replacement text for the **Customer Service** and **Integrity** accordion panels — invent reasonable content in the same tone (professional, confident, specific to a construction company), since those panels are currently empty placeholders waiting for content.

## ISSUE 2 — Accordion box (Safety / Customer Service / Integrity) layout is weak and has too much dead space

Right now each accordion row is a plain bordered box with a huge gap between the header and the toggle icon, and too much vertical whitespace when collapsed. Rebuild it as a tighter, more polished accordion:

```css
.values-accordion {
  display: flex;
  flex-direction: column;
  gap: 12px; /* space BETWEEN items, not inside them */
}

.accordion-item {
  background: var(--color-white);
  border: 1px solid rgba(11, 25, 41, 0.08);
  border-radius: 12px;
  overflow: hidden;
  transition: box-shadow 0.3s ease, border-color 0.3s ease;
}

.accordion-item.active {
  border-color: var(--color-amber);
  box-shadow: 0 8px 24px rgba(232, 163, 61, 0.15);
}

.accordion-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 18px 24px; /* was too tall before — tighten this */
  cursor: pointer;
  background: transparent;
}

.accordion-header .accordion-title {
  font-family: 'Oswald', sans-serif;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  font-size: 1rem;
  color: var(--color-navy-deep);
  display: flex;
  align-items: center;
  gap: 10px;
}

/* small colored dot before each title instead of the underline bar sitting oddly below it */
.accordion-header .accordion-title::before {
  content: '';
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--color-amber);
  flex-shrink: 0;
}

.accordion-toggle {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  background: var(--color-navy-deep);
  color: var(--color-white);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.3s ease, background 0.3s ease;
  flex-shrink: 0;
}

.accordion-item.active .accordion-toggle {
  background: var(--color-amber);
  transform: rotate(180deg);
}

.accordion-body {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.35s ease, padding 0.35s ease;
  padding: 0 24px;
}

.accordion-item.active .accordion-body {
  max-height: 300px; /* adjust if text is longer */
  padding: 0 24px 20px 24px;
}

.accordion-body p {
  margin: 0;
  font-size: 0.95rem;
  line-height: 1.65;
}
```

Key changes from what exists now:
- Remove the underline/progress-bar-looking line that currently sits below each header — replace it with the small dot bullet next to the title instead (cleaner, less like a stray layout artifact).
- Collapse the empty vertical space when a panel is closed — closed panels should be a slim single row, not a tall empty box.
- Toggle icon becomes a circular amber button that rotates 180° when open, instead of a plain arrow icon sitting in its own box.
- Add a colored left-border/glow + subtle shadow to whichever panel is currently open, so it's visually obvious which one is active.
- Make sure only one panel is open at a time (standard accordion behavior) — check the existing JS handles this; if it doesn't, add the class toggle logic to close others when one opens.

After this batch, reload the page and confirm: no leftover lorem-ipsum-style text anywhere in this section, paragraph text has proper line-height and color (not default black Times-looking text), and the accordion no longer has large gaps when collapsed.
