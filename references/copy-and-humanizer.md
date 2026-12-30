# Copy and Humanizer Rules

Read this file in **Stage 3** and run a dedicated pass over every user-facing string.

## 1. Synaptech Writing Rules

- **Active voice and present tense:** Write "The app saves the file", not "The file will be saved."
- **Short sentences:** Put one idea in each sentence. Aim for 20 words or fewer (25 words max for descriptive text).
- **Clear modal verbs:** Use **must** for requirements, **can** for options, and **will** for outcomes. Avoid "should", "may", or "might" where a clearer verb works.
- **One word for one meaning:** Keep terms consistent everywhere. Choose simple words ("use", not "utilize"). Keep domain terms exact; define them once only if a newcomer needs it.
- **Address the user as "you":** Use imperative verbs for actions ("Select the file", "Save changes" instead of "Submit"). Keep action names consistent from button to toast ("Publish" -> "Published").
- **Condition before instruction:** Write "If the file is over 50 MB, split it."
- **Minimal, user-only text:** Show only what the user strictly needs to understand or act. Never report internal, technical, or "how it works" implementation details (engines, pipelines, storage internals, or architecture notes) in the UI.
- **Direct error and empty states:** Explain what happened and how to fix it in plain language. Never apologize or blame. Use empty states to invite the user to act.
- **Rewrite safety:** Keep facts, numbers, requirement strength, placeholders (`{count}`), and translation keys intact. Never alter code, commands, identifiers, quotes, or legal text.

## 2. Humanizer Rules (with Examples)

### Cut staging contrasts (`not X, but Y`)
Remove *not X, but Y*, *not just X, but Y*, *it's not X, it's Y*, and clipped tails ("..., no guessing") unless correcting a real misconception.
- **Before:** "It's not just a dashboard, it's a workspace for decisions. The options come from the selected item, no guessing."
- **After:** "The dashboard groups your active decisions. The options come from the selected item so you do not have to guess."

### Cut one-line closers and dramatic fragments
Remove repeating summary lines ("That is the real win.", "Let that sink in.") and fragment chains.
- **Before:** "Caching cuts repeat work. That is the real win. No setup. No noise."
- **After:** "Caching cuts repeat work without extra setup."

### Cut staged openers and fake objections
Remove "Let's dive in", "Here's what you need to know", "Honestly?", "To be clear", and "A tempting approach would be...". Start with the point.
- **Before:** "Here's what you need to know: this isn't mainly about speed. The real question is reliability."
- **After:** "Reliability matters more than raw speed here."

### Avoid forced triads
Use three-item lists only when the meaning has three distinct parts.
- **Before:** "Expect speed, clarity, and seamless simplicity."
- **After:** "The interface loads fast and keeps labels clear."

### Avoid em-dash and en-dash spam
Replace em dashes (`—`) and en dashes (`–`) with periods, commas, colons, or parentheses unless matching a user sample.
- **Before:** "The new filter — added in v2 — updates results live."
- **After:** "The new filter, added in v2, updates results live."

### Cut inflated or salesy words
Remove *crucial, pivotal, delve, tapestry, landscape (abstract), testament, showcase, underscore, robust (figurative), meticulous, vibrant, breathtaking, nestled, seamlessly*. Use *is, are, has* instead of *serves as, boasts, features*.
- **Before:** "The panel serves as a robust hub that seamlessly showcases your metrics."
- **After:** "The panel shows your metrics."

### Avoid decorative formatting
Use sentence case for headings. Avoid bold-label lists (`- **Speed:** ...`), emoji bullets, and decorative arrows (`→`).
- **Before:**
  - 🚀 **Fast Setup:** Launches in seconds
  - 💡 **Clear Metrics:** Tracks every event
- **After:** "Setup takes a few seconds, and the dashboard tracks every event."

### Lead with the decision
In replies, do not repeat context the reader already knows. State the decision or change first.
