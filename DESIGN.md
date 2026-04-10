# Design System Strategy: The Kinetic Bloom

## 1. Overview & Creative North Star
**Creative North Star: "Precision Grace"**

This design system rejects the "rugged and greasy" stereotypes of traditional motorcycling in favor of an editorial, high-end experience that balances technical mastery with organic empowerment. We move beyond the "template" look by embracing **Asymmetric Balance** and **Atmospheric Depth**. 

Instead of rigid grids, we utilize generous whitespace and overlapping elements to mimic the fluid motion of a rider leaning into a curve. The goal is to make the user feel safe through professional structure, but empowered through a visual language that feels bespoke, light, and sophisticated. We are not just building a school; we are curated an aspirational lifestyle.

---

## 2. Colors: Tonal Sophistication
Our palette is a dialogue between the technical (Professional Teals) and the human (Warm Corals and Purples).

### The "No-Line" Rule
**Explicit Instruction:** Prohibit the use of 1px solid borders for sectioning. Boundaries must be defined solely through background color shifts. For example, a `surface-container-low` section should sit directly against a `surface` background to create a "zone" without a harsh structural line.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers—like stacked sheets of fine, heavy-stock paper.
*   **The Base:** `surface` (#f9f9fa).
*   **The Inset:** Use `surface-container-low` for large content areas.
*   **The Lift:** Use `surface-container-lowest` (#ffffff) for primary cards to make them appear "closer" to the user.
*   **The Focus:** Use `surface-container-high` for interactive sidebars or utility panels.

### The "Glass & Gradient" Rule
To escape the "flat" look, apply a subtle gradient to Hero backgrounds and Main CTAs transitioning from `primary` (#006b61) to `primary-container` (#86efdf). For floating navigation or overlays, use **Glassmorphism**: a background color of `surface` at 70% opacity with a `20px` backdrop-blur.

---

## 3. Typography: The Editorial Voice
We pair the geometric precision of **Plus Jakarta Sans** with the humanistic clarity of **Manrope**.

*   **Display & Headlines (Plus Jakarta Sans):** These are our "Statement" pieces. Use `display-lg` (3.5rem) with tighter letter-spacing (-0.02em) for hero headlines. The high x-height conveys authority and modernity.
*   **Titles & Body (Manrope):** This is our "Instructional" voice. Manrope’s open terminals make it highly legible and approachable. Use `body-lg` (1rem) for general descriptions to maintain an airy, premium feel.
*   **Labels (Manrope):** Use `label-md` in all-caps with 0.05em letter-spacing for category tags (e.g., "BEGINNER," "TRACK DAY") to provide a technical, organized contrast to the flowing headlines.

---

## 4. Elevation & Depth: Tonal Layering
We do not use shadows to create "pop"; we use them to create "atmosphere."

*   **The Layering Principle:** Depth is achieved by stacking. A `surface-container-lowest` card sitting on a `surface-container-low` background provides a soft, natural lift that mimics high-end interior design.
*   **Ambient Shadows:** When a "floating" effect is required (e.g., a floating action button or a modal), use a shadow with a blur of `32px` and an opacity of `6%`. The shadow color must be a tinted version of `on-surface` (#2f3335), never pure black.
*   **The "Ghost Border" Fallback:** If a divider is functionally required for accessibility, use the `outline-variant` token at **15% opacity**. High-contrast, 100% opaque borders are strictly forbidden.

---

## 5. Components

### Buttons
*   **Primary:** Background: Gradient (`primary` to `primary_dim`). Text: `on_primary`. Corner Radius: `full`. Padding: `12px 32px`.
*   **Secondary:** Background: `secondary_container`. Text: `on_secondary_container`. No border.
*   **Tertiary:** No background. Text: `primary`. Subtle underline (2px) using `primary_fixed` at 40% opacity on hover.

### Cards & Lists
*   **Cards:** Use `surface-container-lowest` with an `xl` (1.5rem) corner radius. 
*   **No Dividers:** Forbid the use of line dividers in lists. Separate items using `16px` of vertical whitespace and subtle background shifts (alternating between `surface` and `surface-container-low`).

### Input Fields
*   **Surface:** `surface-container-highest` with a `md` (0.75rem) corner radius.
*   **Active State:** Instead of a heavy border, use a 2px bottom-accent in `primary` and a subtle inner glow.

### Specialized Component: The "Confidence Gauge"
For a riding school, we need a custom progress component. Use a wide, pill-shaped track (`surface-container-high`) with a flowing gradient fill (`tertiary` to `tertiary_fixed`) to track a student's license progress.

---

## 6. Do’s and Don’ts

### Do:
*   **Embrace Asymmetry:** Place a `display-md` headline on the left and an overlapping image container on the right to create dynamic energy.
*   **Use Generous Padding:** If you think there is enough whitespace, add 20% more. Premium design requires "breathing room."
*   **Roundedness:** Stick to `xl` (1.5rem) for cards and `full` for buttons to maintain the "Safe & Friendly" promise.

### Don’t:
*   **Don't use pure black:** Use `on-background` (#2f3335) for text to keep the interface soft and readable.
*   **Don't use "Motorcycle Red":** Avoid aggressive, high-saturation reds. Use our `secondary` coral (#a43e24) for energy and `error` (#ac3434) only for critical alerts.
*   **Don't Box Everything In:** Let images bleed off the edge of the screen or intersect with text blocks to create a layered, editorial feel.