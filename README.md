# Editorial Legal-Tech Design System (Legora-derived structure)

What's here
- DESIGN-SYSTEM.md          The governing spec: intent, tokens, layout, nav, section anatomy, components, motion, page templates. Give this to Claude Design / any agent as the design system.
- tokens.css                Every value as CSS custom properties, with base type styles. Drop into a project.
- claude-design-canvas/     The two artboards (system sheet + home page template) and canvas.json used for the Claude Design canvas.
- reference-screenshots/    17 captures of the reference site, numbered in page order. For your eyes when briefing; not for reuse.

How to use in Claude Design
1. Attach DESIGN-SYSTEM.md and tokens.css to the project as the design system.
2. Open the published canvas (Editorial Legal-Tech System) to see the tokens, components and the full home-page anatomy rendered.
3. Swap --color-brand*, --font-sans, --font-display and the wordmark for each client. Keep neutrals, fluid root, radii and motion.

Fonts
The reference uses licensed faces (Aktiv Grotesk VF, Suisse Intl, Rhymes Display, Domaine Display Narrow). tokens.css maps them to open substitutes with close metrics: Schibsted Grotesk (sans), Instrument Serif (editorial/display), Geist Mono (data). Playfair Display italic is used as-is for quote marks (it is on Google Fonts).
