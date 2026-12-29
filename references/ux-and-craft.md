# UX Laws, Engineering, and Craft

Read this file in **Stage 2** before writing UI code.

## 1. Engineering, Traceability, and Ponytail Discipline

- **Map the blast radius first:** Read the code you touch. List every caller, test, fixture, config, and export your change must reach, and check what it can break for users.
- **Pahl & Beitz Triad:**
  - **Clarity:** Make every element's function and state clear at a glance.
  - **Simplicity:** Use fewer parts, fewer steps, and fewer special cases. Prefer proven patterns; give a concrete reason for novelty.
  - **Safety:** Prevent errors upfront, preserve user work on failure, and design with explicit margins.
- **Traceability:** Every UI element must map to a user need. An element without a user need is bloat. A requirement without a check is a wish.
- **Ponytail (Smallest complete change):** Skip unrequested features, options, wrappers, abstractions, or "for later" code. Reuse existing codebase components first, then platform features, then installed packages. Deletion beats addition.
- **Composable components:** Prefer composition over configuration (`<Card><CardHeader>...`). Keep each component's implementation, tests, stories, and local hooks together.
- **Never cut essentials:** Keep validation at trust boundaries, error handling that prevents data loss, security, accessibility, and anything the user asked for.
- **Checks and shortcuts:** Add a small test or self-check for new non-trivial logic. If you take a shortcut with a known limit, mark it in code as `shortcut: <the limit>, <when to upgrade>`.
- **5 UI states:** Every screen or interactive component must handle **default, loading/optimistic, empty, error, and disabled** states.

## 2. Core UX Rules (20 Laws)

1. **Reduce choices (Hick):** Give each screen one clear purpose. Remove low-priority options, split complex choices into steps, and recommend an option when users might hesitate.
2. **Large, nearby targets (Fitts):** Make hit areas at least **44×44px** on touch/mobile and **40×40px** in dense desktop UI. Extend smaller visible icons with a pseudo-element and never overlap targets. Place actions beside the content they affect, and put submit buttons near the last input.
3. **Familiar patterns (Jakob):** Put navigation, search, settings, and account controls where users expect them.
4. **Group by proximity:** Use spacing to group related controls and extra space to separate unrelated groups. Do not use borders when spacing shows the grouping.
5. **Chunk content (Miller):** Split long forms and text into small groups with clear headings. Never ask users to remember details across screens.
6. **Respond within 400ms (Doherty):** Acknowledge every user action right away with loading, processing, or safe optimistic states.
7. **One primary action (Von Restorff):** Give the primary button the strongest visual weight; keep secondary actions quieter.
8. **Put essentials first (Serial Position):** Lead with the most important information and place the final action at the end.
9. **End flows clearly (Peak-End):** End multi-step flows with a completion state that confirms what happened and states what comes next.
10. **Show progress (Zeigarnik & Goal-Gradient):** Show completed and remaining steps in multi-step flows, and save progress so users can resume.
11. **Simplify structure (Prägnanz):** Remove visual noise and make hierarchy clear at a glance.
12. **Sensible defaults:** Preselect the safest, most common option and prefill known data. Never default to unexpected commitments; make defaults easy to change.
13. **Prevent and recover from errors (Postel):** Accept common input formats, state rules before submission, and warn before destructive actions. On error, keep user input, explain the fix in plain words, and offer undo, retry, or cancel.
14. **Stay consistent (Similarity & Connectedness):** Give similar actions the same look and behavior. Visually connect controls to what they affect.
15. **Cut task time (Parkinson):** Remove extra steps and unnecessary confirmations. Offer shortcuts for repeat actions.
16. **Reveal complexity gradually (Tesler):** Show essential controls first; place advanced options behind progressive disclosure.

### Landing, Signup, and Onboarding
- **5-second clarity (CRO):** Show what the product is, who it is for, and the main benefit above the fold.
- **Minimum Path to Value:** Remove every extra step between signup and the user's first real outcome. Let users act instead of reading tutorials.
- **Endowed progress:** Start onboarding checklists with a step already done when honest, and focus the first session on one goal.

## 3. Surfaces, Typography, Motion, and Accessibility

### Surfaces and Typography
- **Concentric border radius:** `outerRadius = innerRadius + padding`.
- **Optical alignment:** Adjust play triangles, asymmetric icons, and icon+text buttons by eye when geometric centering looks off.
- **Shadows for depth, borders for structure:** Use layered transparent `box-shadow` for elevation. Keep borders for dividers, separators, and selected/focus states.
- **Image outlines:** Add a `1px` outline (`oklch(0 0 0 / 0.1)` light, `oklch(1 0 0 / 0.1)` dark) instead of tinted neutrals.
- **Text rendering:** Set `-webkit-font-smoothing: antialiased` on root, `font-variant-numeric: tabular-nums` on dynamic numbers, `text-wrap: balance` on headings, and `text-wrap: pretty` on body text.
- **Icons:** Match stroke weight to text weight (`1.5px` beside 400 text, `2px` beside 600). Use one `currentColor` SVG per icon and style states via CSS (outline default, fill active). Never mix icon sets on one surface.

### Motion and Fluidity
- **Instant press feedback (`0.97`):** Respond on pointer-down, not release. Use `scale(0.97)` on press (`active:scale-[0.97]`), and offer a `static` option when distracting.
- **Interruptible and direct:** Use CSS transitions or velocity-aware springs for interactive states. For drag, swipe, or drawers, track the pointer 1:1.
- **Targeted properties only:** Never use `transition: all` or `will-change: all`. Only animate `transform`, `opacity`, or `filter`. Never animate `width`, `height`, `top`, or `left`.
- **Restrained motion:** Make exits softer than enters (small `translateY`, `ease-out`). Stagger infrequent entrances by ~100ms, never routine hover or typing. Set `initial={false}` on `AnimatePresence`.
- **Icon swaps:** Cross-fade or animate with `scale(0.25 -> 1)`, `opacity(0 -> 1)`, `blur(4px -> 0px)` (`duration: 0.3, bounce: 0` or `cubic-bezier(0.2, 0, 0, 1)`).
- **Never motion-only:** Pair every animated state change with a static cue (color, icon, or label).

### Accessibility Floor
- **Keyboard and focus:** Every interactive element must be keyboard-reachable with an instant, visible `:focus-visible` ring.
- **Reduced motion:** Honor `prefers-reduced-motion: reduce` for all animations and transitions.
- **Semantics and contrast:** Use semantic HTML (`button`, `a`, `nav`, `main`, ordered headings), clear labels/ARIA, and WCAG-compliant contrast down to mobile.
