# Stunner — Make It Beautiful

Take a functionally complete project and transform its UI into something visually stunning through a mockup-driven, iterative process.

## Philosophy

Show, don't tell. The user sees visual mockups before any code changes. Iterate on the visuals until they're excited. Only then implement.

## Mockup Method

All mockups are built as **standalone HTML/CSS prototypes** — not generated images. Each mockup is a single HTML file with inline CSS, opened in the browser and screenshotted for the user.

Why: fast to generate, pixel-perfect, iterable, and the prototype code informs the final implementation directly.

Save mockup files to a `stunner-mockups/` directory in the project.

## Trigger

The user has a working project and wants to improve the visual design. The app should be functionally sound — stunner focuses on aesthetics, not features.

## Workflow

### Phase 1: Audit

1. **Detect the framework** — scan for React, Vue, Svelte, Next, etc. Read config files to understand the styling approach (Tailwind, CSS Modules, styled-components, plain CSS, etc.).
2. **Map the UI surface** — identify all pages, layouts, and key components.
3. **Screenshot the current state** — capture every page as-is ("before" shots).
4. **Identify the app's personality** — what kind of product is this? SaaS dashboard? Consumer app? Developer tool?

Present the audit summary and confirm which pages/components are in scope.

### Phase 2: Aesthetic Direction

Present **5-6 visual directions** as HTML/CSS prototype mockups of the app's most important screen.

Always include these core directions:

| Direction | Vibe |
|-----------|------|
| **Bold & Vibrant** (default) | Rich color palette, strong contrast, dynamic layouts, confident typography |
| **Modern Minimal** | Generous whitespace, sharp typography, monochromatic with one accent |
| **Dark & Premium** | Dark backgrounds, glowing accents, glassmorphism, sleek and techy |
| **Warm & Organic** | Rounded shapes, earthy tones, soft gradients, friendly and approachable |

Plus **2-3 out-of-the-box ideas** tailored to the specific product. Examples:
- **Retro terminal** — monospace type, green-on-black accents, CRT scan lines
- **Editorial/magazine** — dramatic typography, asymmetric layouts, print-inspired
- **Neon brutalist** — raw, oversized type, neon accents, anti-design that still works
- **Illustrated/playful** — hand-drawn elements, quirky illustrations, bouncy animations
- **Luxury/fashion** — extreme whitespace, thin serif fonts, muted palette

Choose out-of-the-box options based on what would actually work for the product type.

**For each direction:**
1. Create a standalone HTML file with inline CSS rendering the app's main screen in that aesthetic
2. Use Google Fonts via CDN. Use real CSS for shadows, gradients, border radius, spacing.
3. Include realistic content — not lorem ipsum
4. Save to `stunner-mockups/direction-[name].html`

**Present all directions and ask the user to react.** Iterate until satisfied — modify the HTML/CSS and re-present. No limit on rounds.

### Phase 3: Brand Vibe

Once the aesthetic direction is locked:
1. **Brand personality** — 3-5 adjectives that capture the vibe
2. **App name typography** — font, weight, treatment
3. **Favicon concept** — simple favicon as SVG
4. **Color naming** — meaningful names for palette colors (not "blue-500" but "electric", "midnight")
5. **Voice alignment** — formal, casual, playful, technical, etc.

Present as a brand vibe card for approval.

### Phase 4: Design System

Codify the approved direction:

**Colors:** Primary, secondary, accent, semantic (success/warning/error/info), neutral scale, dark mode variants.

**Typography:** Font pairing (display + body), type scale (hero → caption) with sizes, weights, line heights, letter spacing.

**Spacing:** Spacing scale, component padding conventions, section spacing.

**Shadows:** Shadow scale (subtle → floating), tinted to match palette.

**Borders:** Border radius scale, width and color conventions.

**Animations:** Timing curves, duration scale (fast 150ms, normal 300ms, slow 500ms), standard animations (fade-in, slide-up, scale-in, hover-lift).

**Component states:** Default → Hover → Active/Pressed → Focus → Disabled → Loading.

Save as a design system file appropriate to the framework (e.g., `DESIGN_SYSTEM.md`, `theme.ts`, tailwind config extensions, CSS custom properties).

### Phase 5: Page Mockups

For **every page** in scope:
1. Create an HTML/CSS prototype fully redesigned using the approved design system
2. Save to `stunner-mockups/page-[name].html`
3. Present to the user
4. Iterate based on feedback — no limit on rounds
5. Move to next page only when current one is approved

After all pages approved, present the full set together as a final consistency check.

**Create a shared stylesheet** `stunner-mockups/shared-styles.css` with all design tokens as CSS custom properties. Each page prototype links to this for consistency.

### Phase 6: Implement

For each page:
1. Update the design system tokens in code if not already done (first page only)
2. Restyle the page to match the approved mockup
3. Add component states — hover, focus, active, disabled, loading, empty, error
4. Add animations — entrance animations, hover effects, transitions
5. Compare the live result to the approved mockup
6. Present before and after to the user

### Phase 7: Polish Pass

1. **Responsive refinement** — test at mobile (375px), tablet (768px), desktop (1440px). Each breakpoint should feel intentionally designed.
2. **Micro-interactions** — button press feedback, form focus animations, success/error animations, scroll-triggered reveals, loading skeletons.
3. **Dark mode** (if included) — proper palette adjustments, not just inversion.
4. **Consistency sweep** — spacing, typography, colors, interactive states, animation timing.
5. **Final screenshots** — "after" shots of every page.
6. **Present before/after** for every page.

### Phase 8: Handoff

1. Save the design system document
2. Create `UI_CHANGELOG.md` summarizing: direction chosen, design system overview, pages restyled, key decisions
3. Commit with message: `style: transform UI with stunner design system`

## Interaction Guidelines

- **Visuals first, code second.** Never restyle code without an approved mockup.
- **Iterate without frustration.** Be patient with iteration. Each round gets closer.
- **Be opinionated but flexible.** Start with a strong recommendation. Adapt without resistance.
- **Details are the difference.** Hover states, shadow quality, animation timing, spacing rhythm — these separate "nice" from "show-stopper".
- **Real content matters.** Use realistic text, plausible names, actual-looking data.
- **Respect the framework.** Implement using whatever styling approach the project already uses.
- **Before and after.** Always show the transformation.
