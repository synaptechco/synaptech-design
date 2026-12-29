# synaptech-design

`synaptech-design` is a UI, UX, and copy design skill by [Synaptech](https://synaptechco.com/). It guides an AI agent through four stages before you ship interface changes or product copy.

You can use it for new pages, redesigns, small UI fixes, design reviews, and copy updates. Stage 3 uses the rules from [`synaptech-writing`](https://github.com/synaptechco/synaptech-writing) and a humanizer pass.

## Install

If you use the Skills CLI, run:

```bash
npx skills add synaptechco/synaptech-design
```

If you install manually for Claude Code, clone this repository into your user skills folder:

```bash
git clone https://github.com/synaptechco/synaptech-design.git ~/.claude/skills/synaptech-design
```

If you use another agent that supports `SKILL.md`, clone this repository into that agent's skills folder.

For the copy pass in Stage 3, install [`synaptech-writing`](https://github.com/synaptechco/synaptech-writing) alongside this skill.

## Task routing

| Request | Stages to run |
| --- | --- |
| New page, screen, or redesign | Stage 1, Stage 2, Stage 3, Stage 4 |
| Small UI refinement or bug fix | Read context, then Stage 2, Stage 3, Stage 4 |
| UI or UX review | Check against the three files in `references/` |
| Copy or docs only | Stage 3 only |

## The four stages

| Stage | Reference | Focus |
| --- | --- | --- |
| 1. Frame, plan, and critique | `references/visual-and-plan.md` | Read project context and tokens, compare options, write a design plan, and check for AI-template traps |
| 2. Build | `references/ux-and-craft.md` | Apply Pahl & Beitz, Ponytail scope control, 20 UX laws, all five UI states, focus rings, and press feedback |
| 3. Copy and humanizer pass | `references/copy-and-humanizer.md` | Review every user-facing string for plain, active wording and remove AI writing patterns |
| 4. Hard floor gate and handoff | `SKILL.md` | Verify tokens, overflow, motion, focus, and all five states, then print the preview link and test checklist |

## Repository structure

- `SKILL.md` defines the four stages, task routing, and hard floor checklist.
- `references/visual-and-plan.md` covers decision rules, visual principles, layout floors, and AI-convergence traps.
- `references/ux-and-craft.md` covers engineering discipline, 20 UX laws, motion rules, and accessibility floors.
- `references/copy-and-humanizer.md` covers the Synaptech writing rules and humanizer rules with before-and-after examples.

## License and attribution

Synaptech LLC licenses its files in this repository under the Apache License 2.0. See `LICENSE` and `NOTICE` for details.

The Apache License 2.0 does not grant permission to use Synaptech trademarks, trade names, or product names.
