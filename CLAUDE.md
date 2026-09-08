# Editorial Legal-Tech Design System

This repo IS the design system. When building any page or component from it:

1. Read DESIGN-SYSTEM.md first. It is the governing spec (intent, layout, nav, section anatomy, components, motion, page templates).
2. Use the values in tokens.css verbatim. Never round sizes to a 4/8px grid; the fluid root (`clamp(13.714px, 9.9965px + 0.347vw, 16px)`) and rem units are load-bearing.
3. Headings are regular weight with negative tracking. No drop shadows anywhere; hairlines only. All controls are 30px tall pills.
4. Motion is opacity-only reveals (.4–.6s, cubic-bezier(.12,.23,.5,1), staggered .25/.3/.4/.5s), width expansion on hover (.5s cubic-bezier(.625,.05,0,1)), and one pinned 300vh scroll stage per page. Respect prefers-reduced-motion.
5. Brand is swappable: change --color-brand, --color-brand-deep, --color-brand-deepest, --font-sans, --font-display, and the wordmark. Keep everything else.
6. claude-design-canvas/ holds the two Claude Design artboards (system sheet + home page template). Bracketed text there is placeholder, never ship it.
7. reference-screenshots/ are reference captures of a third-party site used to derive the structure. Do not reuse their imagery, wordmark or copy.

To sync into Claude Design from Claude Code: `/design-sync` from this directory (after `claude mcp add --scope user --transport http claude-design https://api.anthropic.com/v1/design/mcp` and `/design-login`).
