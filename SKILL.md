---
name: synaptech-design
description: Unified Synaptech design workflow for UI, UX, visual craft, frontend engineering, and copy. Enforces a 4-stage process (Plan and Anti-Slop Critique, Build, Copy and Humanizer Pass, Hard Floor Gate and Chrome Handoff) with 0.97 press feedback, 20 UX laws, Pahl & Beitz, Ponytail, and Synaptech writing. Use when designing, building, revising, or reviewing any UI, page, flow, component, or product copy.
---

# Synaptech Design

Follow these four stages in order. Do not skip straight to code on new UI or redesigns.

## Task Routing

| Request | Stages to run |
| --- | --- |
| **New page, screen, or redesign** | Stage 1 -> Stage 2 -> Stage 3 -> Stage 4 |
| **Small UI refinement or bug fix** | Read context -> Stage 2 -> Stage 3 -> Stage 4 (keep incumbent visual identity) |
| **UI or UX review** | Check against `references/visual-and-plan.md`, `references/ux-and-craft.md`, and `references/copy-and-humanizer.md` |
| **Copy or docs only** | Stage 3 only |

---

## Stage 1: Frame, Plan, and Anti-Slop Critique

Read [references/visual-and-plan.md](references/visual-and-plan.md) before starting.

1. **Read project context:** Check `DESIGN.md`, `PRODUCT.md`, `engineering/state.md`, and existing theme tokens. Match the existing styling stack (Tailwind, CSS variables, CSS-in-JS, or plain CSS). Never add a second styling system.
2. **Define the target:** State the user's primary goal, constraints, and exit criteria. Look up facts in the codebase yourself; ask the user only for preferences or decisions, and include your recommendation. Tag inferred details as `ASSUMPTION`.
3. **Compare 2 or 3 real options:** Set criteria before scoring. Use the ±10% sensitivity check and reversibility tie-breaker for big layout or flow choices. When extending an existing themed app, keep its incumbent tokens without asking; on new apps or redesigns, pitch 2–3 distinct visual/mood directions with one clear recommendation so the user can lock a direction in one reply.
4. **Write a compact Design Plan:**
   - **Color:** 4 to 6 named hex tokens (60-30-10 rule by default: 60% primary canvas/surface, 30% secondary surface or rail/well, 10% accent; 90/10 ultra-neutral remains an option when minimal restraint fits).
   - **Type:** Font families, scale, and roles.
   - **Layout:** One-sentence concept, ASCII wireframe, alignment, and density mode (spacious for marketing/reading; compact and keyboard-fast for app UI).
   - **What makes it distinct:** The single bold choice; keep everything else quiet.
5. **Critique the plan before coding:** Check your plan against the AI-convergence traps in `references/visual-and-plan.md`. If it looks like a default template you would produce for any similar prompt, revise it and state what changed before writing code.

---

## Stage 2: Build (UX, Engineering, and Craft)

Read [references/ux-and-craft.md](references/ux-and-craft.md) before writing UI code.

Apply:
- **Pahl & Beitz Triad:** Clarity, Simplicity, Safety.
- **Traceability and Ponytail:** Every UI element must serve a user need. Skip unrequested options, wrappers, or abstractions. Map callers and tests before editing; leave a small check for new non-trivial logic.
- **All 5 UI states:** Implement `default`, `loading/optimistic`, `empty`, `error`, and `disabled`.
- **20 UX laws and craft:** ≥40×40px desktop / ≥44×44px touch targets, `<400ms` feedback, concentric radii (`outer = inner + padding`), `scale(0.97)` on pointer-down, `tabular-nums`, and accessible keyboard/reduced-motion support.

---

## Stage 3: Dedicated Copy and Humanizer Pass

Read [references/copy-and-humanizer.md](references/copy-and-humanizer.md) and review **every user-facing string** (headings, labels, buttons, empty states, errors, toasts) as a separate pass after building.

- Apply `synaptech-writing`: minimal text (strictly what the user needs to act; zero internal, technical, or "how it works" implementation details), active voice, present tense, ≤20 words per sentence, `must`/`can`/`will` modals, consistent action names (`Publish` -> `Published`), condition before instruction.
- Apply `humanizer`: strip *not-X-but-Y* contrasts, one-line closers, staged openers, forced triads, em-dash spam, inflated words, and decorative formatting.
- Protect code, placeholders (`{count}`), and translation keys.

---

## Stage 4: Hard Floor Gate and Chrome Handoff

Verify these non-negotiable items in your code before finishing:
- [ ] All colors and fonts come from `:root` / theme tokens.
- [ ] `overflow-x: clip` on `html` and `body`; `minmax(0, 1fr)` on image grid tracks; body measure `<80` characters.
- [ ] No gratuitous eyebrows, no single italic/colored word inside a roman heading, no middle-dot meta strings, no status dots inside pills, no dashed borders around drop zones, no `→` glued to links, no purple-to-blue gradients, no cards inside cards, no invented metrics/testimonials.
- [ ] No `transition: all` or `will-change: all`; GPU-composited motion only (`transform`, `opacity`, `filter`); `scale(0.97)` on press.
- [ ] Visible `:focus-visible` ring and `prefers-reduced-motion: reduce` support.
- [ ] All 5 UI states handled.

**Chrome Preview Handoff (do not run a visual self-review or screenshot loop):**
1. Start or reuse the project's dev/preview server, or locate the built static HTML file.
2. Output the exact clickable `http://localhost:<port>/...` or `file:///...` link.
3. List the changed routes/components, interactive states to test, desktop (`1280×800`) and mobile viewports to check, and any skipped checks, known risks, or `shortcut:` limits left in code.
