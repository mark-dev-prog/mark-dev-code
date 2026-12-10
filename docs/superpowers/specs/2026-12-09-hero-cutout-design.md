# Hero photo cut-out — short design

**Intent:** Remove the white wall behind Mark's hero photo so he sits directly on the navy hero, looking neat and blended. Hand and watch must not be visible.

**Approaches**
- **A. Floating cut-out (chosen by Mark):** no card; transparent cut-out over the navy with a soft glow behind and a faded bottom edge.
- B. Navy card: keep the rounded card, fill it with a lighter navy gradient, cut-out inside. Tidier but less blended; not chosen.

**Design**
- New file `mark-cutout.png` (transparent PNG) made from `mark.jpg`; `mark.jpg` is kept untouched.
  - Background removed by flood-filling the near-white wall from the image edges (keeps white highlights inside the face/glasses), with soft, de-fringed edges on hair.
  - Cropped just below the elbows (about 84% of the original height) so the hand/watch are physically gone, and trimmed at the sides to the figure.
- Hero CSS (`.hero-photo`): drop the grey card (background, border, radius, shadow); show the image whole (`object-fit: contain`, anchored bottom); remove the old 1.15× zoom; fade the bottom ~22% into the navy with a mask; add a soft radial glow (orange + light blue, low opacity) behind the figure.
- The "Duda Specialist" circle and "40+ websites delivered" card stay where they are.

**Non-goals:** no other hero changes; no change to layout widths or mobile structure.

**Builder's calls:** exact glow colours/opacity, fade length, cut-out thresholds — tuned by screenshot on desktop and mobile.

**Known limit:** fine hair strands may keep a faint light edge; a dedicated AI cut-out (e.g. remove.bg) can replace `mark-cutout.png` later with no CSS change.
