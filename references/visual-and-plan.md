# Visual Direction, Selection, and Anti-Slop Floor

Read this file in **Stage 1** before writing any UI code.

## 1. Decision and Selection Rules (QFD & Pugh)

- **Set criteria before scoring:** Define evaluation criteria, weights, and pass thresholds before you compare layout or flow options.
- **Compare 2 or 3 real options:** Include keeping or refining the existing pattern as a baseline when applicable. Never pick the first idea and backfill a rationale.
- **Sensitivity check:** If the top two options are within 10%, or if nudging weights by ±10% flips the winner, pick the lower-risk option.
- **Reversibility tie-breaker:** When two architectures or UI patterns are close, pick the one that is easier to change later.

## 2. Design Language Principles

- **60-30-10 color ratio (default):** Anchor 60% in the primary canvas/surface, 30% in a secondary surface or rail/well (allowing tinted rails, thematic warmth, or distinct surface color), and 10% in the accent for primary actions, active states, and focus rings. Keep strong text contrast throughout, and use semantic colors (red, amber, green) only for real status. (90/10 ultra-neutral remains an option when minimal restraint fits.)
- **Tonal surfaces over boxed borders:** Step `canvas` -> `well/rail` -> `surface` using subtle hue-tinted neutrals (and deep tinted surfaces in dark mode, never `#000`/`#111`) instead of wrapping every group in a bordered card or flat gray. Lift cards with hairline-ring shadows (`0 1px 2px rgba(...), 0 0 0 1px rgba(...)`), reserve deeper shadows for floating layers, and style status/category pills as paired soft tints (`*-soft` fill + high-contrast ink).
- **Hierarchy through type and contrast:** Use size, weight, and muted secondary text to show structure instead of extra badges, eyebrows, or divider lines.
- **Mode-matched density:**
  - **Marketing and reading:** Generous whitespace, 1 or 2 focal points per screen, body lines under 80 characters, hero headline + one-sentence value prop + primary CTA visible at `1280×800`.
  - **App UI and dashboards:** Compact, aligned rows, `tabular-nums`, keyboard shortcuts (`Esc` to close), inline edits over modal hops, and recessed-well segmented controls with an elevated active pill for view or mode switches.
- **Real product artifacts:** On product and landing pages, show actual UI, live previews, or real examples instead of abstract gradient blobs or decorative illustrations. For theme, preset, or layout pickers, prefer live mini-UI previews rendered with real tokens over plain text lists or flat color circles.

## 3. AI-Convergence Traps to Critique Against

Before coding, check your Design Plan against these common AI defaults. Unless the user's brief explicitly asks for one, reject it and choose a direction grounded in the subject:

1. **Warm cream (`#F4F1EA`) + high-contrast serif + terracotta/clay (`#D97757`)** as a default "editorial" look.
2. **Near-black (`#0B0B0B`, `#111`) + single acid-green or vermilion accent** as a default "developer" look.
3. **SaaS-card grid:** Content chopped into identical rounded cards with identical soft shadows (`rgba(0,0,0,.1)`) and gradient washes.
4. **Template chrome:**
   - Eyebrow labels above headings (banned unless the content explicitly needs a category or status tag).
   - Middle-dot meta strings (`A · B · C`), status dots inside pills/badges, dashed borders around drop zones (use a tonal surface step or solid hairline instead), or `→` glued to links/buttons.
   - Single italic or recolored word inside a roman headline.
   - Numbered markers (`01 / 02 / 03`) on content that is not an actual sequence.
   - Purple-to-blue gradients, cards inside cards, emojis as UI icons, or hand-drawn browser window chrome.
   - Invented metrics, testimonials, logo walls, or case-study counts.

## 4. Layout and Overflow Floor

- Declare all colors and fonts as tokens at `:root` (or in the theme block).
- Set `overflow-x: clip` (not `hidden` or `100vw`) on `html` and `body`.
- Use `minmax(0, 1fr)` on image-bearing grid tracks.
- Set `overflow-wrap: break-word; min-width: 0` on display headings.
- Cap and center wide containers so gutters grow on large screens while measure stays readable.
