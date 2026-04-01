# Design System: The Obsidian Edge

## 1. Overview & Creative North Star
**Creative North Star: "The Neon Bastion"**

This design system moves away from the cluttered, "budget" feel of traditional gaming marketplaces toward a sophisticated, high-end editorial experience. We are not just building a shop; we are building an atmospheric digital vault. 

By leveraging **Organic Asymmetry** and **Tonal Depth**, we break the rigid 12-column grid. Components should feel like they are floating in a dark, atmospheric nebula. We prioritize breathing room (white space) and layered glass effects over harsh lines, creating a premium "Pro-Gamer" aesthetic that feels authoritative, secure, and cutting-edge.

---

## 2. Colors & Surface Philosophy
The palette is rooted in deep obsidian tones (`#101221`), energized by high-frequency violets and gold accents.

### The "No-Line" Rule
**Explicit Instruction:** Do not use 1px solid borders to define sections. Traditional borders create visual noise that cheapens the experience. Instead, define boundaries through **Background Shifts**. 
- A card (`surface-container-high`) should sit on a background (`surface`) with no stroke. The contrast in value is your boundary.

### Surface Hierarchy & Nesting
Treat the UI as a physical stack of semi-transparent materials.
*   **Base Layer:** `surface` (#101221) — The infinite void.
*   **Section Layer:** `surface-container-low` (#191b29) — Large layout blocks.
*   **Component Layer:** `surface-container-high` (#272938) — Cards, modules, and interactive zones.
*   **Elevation Layer:** `surface-bright` (#363848) — Modals and floating popovers.

### The "Glass & Gradient" Rule
To elevate the gaming aesthetic, use **Glassmorphism** for navigation and floating headers.
*   **Token:** `surface_container` with 60% opacity + `backdrop-filter: blur(20px)`.
*   **Signature Gradients:** For primary CTAs, use a linear gradient: `primary_container` (#4F63E0) to `primary` (#bbc3ff) at a 135° angle. This adds "soul" and depth to buttons.

---

## 3. Typography
We utilize a pairing of **Plus Jakarta Sans** for high-impact display and **Inter** for utility and body.

*   **Display & Headlines (Plus Jakarta Sans):** These are your "Editorial" voices. Use `display-lg` with tight letter-spacing (-0.04em) for hero sections to create a bold, "triple-A" game feel.
*   **Titles & Body (Inter):** Inter provides high legibility for marketplace listings. 
*   **Tonal Scale:** Use `on-surface-variant` (#c5c5d6) for secondary text to ensure the hierarchy is felt, not just seen. Never use pure white for long-form body text; it causes "halo" eye strain on dark backgrounds.

---

## 4. Elevation & Depth

### The Layering Principle
Depth is achieved through **Tonal Layering**. 
- **Pattern:** Place a `surface-container-lowest` card inside a `surface-container-low` section. The "inset" look creates a sense of containment without the need for structural lines.

### Ambient Shadows
Shadows must be "Invisible." 
- **Value:** `0px 24px 48px rgba(0, 0, 0, 0.4)`. 
- Shadows should feel like ambient occlusion in a game engine—soft, diffused, and naturally occurring. 

### The "Ghost Border" Fallback
If accessibility requires a border (e.g., input focus), use the **Ghost Border**:
- `outline-variant` (#454654) at **15% opacity**. It should be a whisper of a line, not a shout.

---

## 5. Components

### Buttons (High-Impact)
*   **Primary:** Gradient fill (`primary_container` to `primary`). 0.5rem radius. Subtle `on-primary-container` inner glow.
*   **Secondary:** Ghost style. No fill, `outline` token at 20% opacity. Text in `primary_fixed`.
*   **Tertiary (The "Gold" Tier):** Reserved for "Premium" or "Sale" actions. Use `tertiary` (#f6be36) with `on-tertiary` text.

### Cards & Marketplace Listings
*   **Constraint:** Forbid divider lines. 
*   **Separation:** Use `spacing-6` (1.5rem) between elements and `surface-container-highest` for hover states.
*   **Visual Interest:** Add a subtle `primary` glow (5% opacity) to the top-left corner of "Featured" cards.

### Input Fields
*   **Fill:** `surface-container-lowest`. 
*   **Border:** None (Ghost Border on focus only).
*   **Label:** `label-md` in `on-surface-variant`.

### Chips (Gaming Categories)
*   **Style:** Pill-shaped (`rounded-full`). 
*   **State:** Unselected chips should blend into the background (`surface-container-low`). Selected chips use a subtle `tertiary` (#f6be36) glow.

---

## 6. Do's and Don'ts

### Do:
*   **Embrace Asymmetry:** Align text to the left but allow images to "break" the container edges to create a dynamic flow.
*   **Use Massive Spacing:** When in doubt, increase the margin. Premium brands breathe; cheap brands crowd.
*   **Layer your Purples:** Use `primary-container` (#4F63E0) for focal points to draw the eye through the dark interface.

### Don't:
*   **Don't use 100% Opaque Borders:** This is the fastest way to make the design look like a template.
*   **Don't use Pure Black (#000):** It kills the depth. Always use the `surface` (#101221) obsidian tone.
*   **Don't Overuse the Gold:** The `tertiary` color is a surgical tool. Use it only for critical "buy" actions or rare items. If everything is gold, nothing is valuable.