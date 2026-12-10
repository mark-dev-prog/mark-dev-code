# Hero Cut-out Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the grey-carded hero photo with a transparent cut-out of Mark that blends into the navy hero, hand/watch gone.

**Architecture:** A one-off PowerShell + inline C# (System.Drawing) script produces `mark-cutout.png` from `mark.jpg`; the hero `<img>` and `.hero-photo` CSS in the single-file site are updated. Verified by headless-Chrome screenshots.

**Tech Stack:** Windows PowerShell 5.1, System.Drawing, headless Chrome; static HTML/CSS.

**Spec:** `docs/superpowers/specs/2026-12-09-hero-cutout-design.md`

## Global Constraints
- `mark.jpg` stays unchanged.
- Hand/watch (starts ~88% of original height) must not appear at any zoom or viewport.
- No hero changes beyond the photo block; badge circle and "40+ websites delivered" card stay.

## Review Focus
- Hair edge against navy: no visible white halo at 100% zoom.
- Bright skin/glasses highlights must not become transparent holes (flood fill only from image border).
- Mobile (≤500px): figure fits, bottom fade doesn't swallow the shoulders, card doesn't cover the face.
- Image load failure: alt text still present.
- Old `transform:scale(...)` zoom fully removed so it doesn't double-crop.

---

### Task 1: Generate `mark-cutout.png`

**Files:**
- Create: `scratchpad/cutout.ps1` (tooling, not shipped)
- Create: `mark-cutout.png`

**Interfaces:**
- Produces: `mark-cutout.png`, transparent PNG, cropped to x≈380–1900, y 0–1710 of the original, scaled ×0.75.

- [ ] **Step 1:** Script: background = pixels with min channel > 185 and (max−min) < 28, flood-filled from all border pixels; alpha 0 there. Foreground pixels within 3px of background get alpha from distance-to-wall-colour, colour decontaminated `c = (c − (1−a)·wall)/a`; alpha blurred 1px.
- [ ] **Step 2:** Run it; verify output by viewing it over a navy background (no halo, no holes, no hand).

### Task 2: Hero CSS + markup

**Files:**
- Modify: `markdev-portfolio.html:46-48` (`.hero-photo` rules), hero `<img>` (`src`, `width`, `height`)

- [ ] **Step 1:** `.hero-photo`: no background/border/radius/shadow, overflow visible; `::before` radial glow (ember + light blue, low opacity). `img`: `object-fit:contain; object-position:50% 100%`, no transform; mask fading bottom ~22%.
- [ ] **Step 2:** Screenshot desktop 1440×900 and mobile 500×900; check Review Focus items.
