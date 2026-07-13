<!-- SEED: re-run /impeccable document once there's code to capture the actual tokens and components. -->
---
name: Wanderson Pinto — Portfolio
description: Personal portfolio of a senior platform/fullstack engineer — print-quality restraint, ink-blue precision, content-first.
---

# Design System: Wanderson Pinto — Portfolio

## 1. Overview

**Creative North Star: "The Well-Set Technical Book"**

This site reads like a print-quality engineering monograph: generous margins, a confident typographic hierarchy, and content that carries all the weight. The personality is calm, precise, confident — quiet authority where the work speaks and nothing shouts. A hiring manager should feel they are reading something *set*, not *decorated*: every claim specific, every number verifiable, every page comfortable to skim on a phone.

The system explicitly rejects the template portfolio (card grids, skill progress bars), the flashy agency site (parallax, animation over substance), the corporate resume page (timeline-and-buzzwords), and the generic AI-generated look (gradient text, cream backgrounds, identical card grids). Restraint here is intentional and crafted, never timid: the craft of the page is itself the proof of engineering standards.

**Key Characteristics:**
- Print-book composition: generous whitespace, measured line lengths, strong margins.
- One accent color used sparingly and exactly; neutrals do the daily work.
- Single sans family with committed weight contrast — hierarchy through type, not ornament.
- Photo-forward hero: name, role, and contact action visible without scrolling.
- Motion as feedback, never as performance.

## 2. Colors

Restrained strategy: tinted neutrals plus one ink-blue/navy accent on ≤10% of any surface.

### Primary
- **Ink Blue / Navy anchor** `[to be resolved during implementation]`: links, primary CTA, active states, the rare emphasis moment. Must not drift into fintech navy-and-gold cliché; resolve a specific, slightly unexpected ink within the family.

### Neutral
- **Page, surface, text, and border neutrals** `[to be resolved during implementation]`: tinted toward the anchor hue (0.005–0.015 chroma), never toward default warm cream. Body text meets ≥4.5:1 contrast.

### Named Rules
**The Ten Percent Rule.** The accent appears on at most 10% of any screen. Its rarity is what makes it read as precision, not decoration.
**The No-Cream Rule.** No warm near-white backgrounds (the AI default). Neutrals tint toward the ink-blue anchor or stay truly neutral.

## 3. Typography

**Display Font:** single sans family `[font to be chosen at implementation — not from the reflex-reject list]`
**Body Font:** same family, regular weights
**Character:** One well-chosen sans doing everything through committed weight and size contrast — the typographic equivalent of a well-engineered system: fewer parts, each doing more.

### Hierarchy
- **Display**: heavy weight, fluid clamp scale (≥1.25 modular ratio), tight but ≥-0.04em tracking. Hero and page titles only.
- **Body**: comfortable reading size, 65–75ch max line length, line-height tuned for skimming on phones.
- **Labels/numbers**: the proof-strip figures and stack lists may use tabular numerals or a mono variant, `[decide at implementation]` — earned here because the brand is literally technical.

### Named Rules
**The Weight-Carries-Hierarchy Rule.** Emphasis comes from weight and size, never from gradient text, color-only headings, or decorative treatments.

## 4. Elevation

Flat by default. Depth is conveyed through spacing, type scale, and neutral layering — like pages of a book, not floating panels. Shadows, if any, appear only as state response (hover, focus) and stay subtle.

### Named Rules
**The Flat-By-Default Rule.** Surfaces are flat at rest; elevation is feedback, not decoration.

## 5. Components

Omitted — no components exist yet. This section populates on the next scan-mode run once the site is built.

## 6. Do's and Don'ts

### Do:
- **Do** keep name, role, and the email CTA visible in the first viewport, with the photo-forward hero.
- **Do** set body text at ≥4.5:1 contrast, 65–75ch measure, mobile-first.
- **Do** use motion as responsive feedback (transitions, state changes) with `prefers-reduced-motion` alternatives everywhere.
- **Do** let specific numbers and live URLs carry emphasis — style the proof, not the adjectives.

### Don't:
- **Don't** build the "template/theme portfolio": generic card grids, skill progress bars, ThemeForest look.
- **Don't** build the "flashy agency site": heavy parallax, choreographed entrances, animation over substance.
- **Don't** build the "corporate resume page": LinkedIn-in-HTML timelines and buzzword chains.
- **Don't** ship the "generic AI-generated look": gradient text, cream backgrounds, identical card grids, tiny uppercase tracked eyebrows above every section.
- **Don't** use side-stripe borders, glassmorphism, or the hero-metric template.
