# Constra Fix-It Prompt — Batch 4
### "What We Do" center photo — paste into OpenCode now

## PROBLEM

The worker photo in the middle of the "What We Do" section is a cutout image sitting directly on plain white background. There's no frame, no context, no depth — it just looks like an unfinished image floating in empty space.

## FIX — give the photo a shaped background, decorative accents, floating stat badges, and a subtle animation

**1. Add a colored background shape behind the photo** so it doesn't float on bare white:

```css
.worker-photo-wrap {
  position: relative;
  display: flex;
  justify-content: center;
  align-items: flex-end;
  height: 100%;
}

.worker-photo-wrap::before {
  content: '';
  position: absolute;
  width: 340px;
  height: 340px;
  top: 10%;
  border-radius: 50% 50% 45% 55% / 55% 45% 55% 45%; /* organic blob shape, not a plain circle */
  background: linear-gradient(135deg, var(--color-amber) 0%, var(--color-navy) 100%);
  opacity: 0.15;
  z-index: 0;
  animation: blobMorph 8s ease-in-out infinite;
}

@keyframes blobMorph {
  0%, 100% { border-radius: 50% 50% 45% 55% / 55% 45% 55% 45%; }
  50% { border-radius: 45% 55% 50% 50% / 50% 50% 45% 55%; }
}

.worker-photo-wrap img {
  position: relative;
  z-index: 1;
  filter: drop-shadow(0 20px 30px rgba(11, 25, 41, 0.25));
}
```

**2. Add a dotted pattern accent** in one corner near the photo for texture (construction-blueprint feel):

```css
.worker-photo-wrap::after {
  content: '';
  position: absolute;
  bottom: 5%;
  right: 8%;
  width: 100px;
  height: 100px;
  background-image: radial-gradient(var(--color-amber) 2px, transparent 2px);
  background-size: 16px 16px;
  opacity: 0.4;
  z-index: 0;
}
```

**3. Add two floating stat/badge cards overlapping the photo** — this fills the dead space and adds credibility at a glance. Place one near the top-left of the image and one near the bottom-right:

```html
<div class="floating-badge floating-badge--top">
  <span class="badge-number">17+</span>
  <span class="badge-label">Years Experience</span>
</div>

<div class="floating-badge floating-badge--bottom">
  <span class="badge-number">1,482</span>
  <span class="badge-label">Projects Delivered</span>
</div>
```

```css
.floating-badge {
  position: absolute;
  z-index: 2;
  background: var(--color-white);
  border-radius: 14px;
  padding: 14px 20px;
  box-shadow: 0 12px 30px rgba(11, 25, 41, 0.15);
  text-align: center;
  animation: floatUpDown 4s ease-in-out infinite;
}

.floating-badge--top {
  top: 8%;
  left: -5%;
  animation-delay: 0s;
}

.floating-badge--bottom {
  bottom: 8%;
  right: -5%;
  animation-delay: 1.5s;
}

.badge-number {
  display: block;
  font-family: 'Oswald', sans-serif;
  font-weight: 700;
  font-size: 1.4rem;
  color: var(--color-amber-dark);
}

.badge-label {
  display: block;
  font-size: 0.75rem;
  color: var(--color-steel);
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

@keyframes floatUpDown {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}
```

**4. Add a subtle entrance animation** so the photo and badges fade/scale in when the section scrolls into view (reuse the `.reveal` / IntersectionObserver pattern from Batch 1 if already added — apply `.reveal` to `.worker-photo-wrap` and both `.floating-badge` elements with a staggered delay):

```css
.floating-badge.reveal {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}
.floating-badge.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}
.floating-badge--bottom.reveal {
  transition-delay: 0.2s;
}
```

## RESULT TO CHECK

After this, the center image should have: a soft organic amber/navy blob glowing behind it (not a flat white background), a small dotted texture accent near one corner, two floating white badge cards ("17+ Years Experience" and "1,482 Projects Delivered") gently bobbing up and down, and everything fading into view on scroll instead of appearing instantly. Confirm on smaller screens (tablet/mobile width) that the floating badges don't overflow outside the container — if they do, add a media query to reposition them inward (e.g. `left: 0` / `right: 0` instead of negative percentages) below 768px width.
