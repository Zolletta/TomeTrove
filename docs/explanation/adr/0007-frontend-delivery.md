# ADR 0007: Multi-page app with one mini-SPA per page

- Status: Accepted
- Date: 2026-11-29

## Context

TomeTrove needs interactive pages: wish lists with search and filters, book details with prices, preferences, CSV import, alerts and public shared lists. The pages consume only the REST API ([ADR 0008](0008-http-routing.md)), which returns JSON. The author's mental model is request-response per page, as in PHP. The UI is designed in Figma, whose Dev Mode exports HTML with Tailwind classes. A full single-page application, with client-side routing, global state and a large bundle, is more than TomeTrove needs.

## Options

1. **Multi-page app, one Alpine.js mini-SPA per page, Tailwind CSS.** Chosen.
2. **Multi-page app with Preact or React per page.** Rejected: Figma's HTML would have to be rewritten as JSX, a bigger shift from PHP.
3. **Static HTML with vanilla TypeScript.** Rejected: too much boilerplate for reactive forms and lists.
4. **Server-side rendering in the Worker (Hono JSX) or HTMX.** Rejected: the backend returns JSON only.
5. **A full SPA (React, Vue or Svelte with Vite).** Rejected: client-side routing and bundle size for no benefit.
6. **A component library (Material UI, Mantine, Materialize).** Rejected: it brings its own JavaScript or framework, which fights Alpine for the DOM and Figma's output.

## Decision

The frontend is a multi-page application served by the Worker as static assets. Every page is its own HTML document; navigation is a full page load. Inside each page, a small [Alpine.js](https://alpinejs.dev/) app fetches from the REST API and handles the page's interactivity. Styling uses [Tailwind CSS](https://tailwindcss.com/) utility classes, starting from the Figma export.

- **Icons**: [Phosphor Icons](https://phosphoricons.com/), regular weight, only the icons in use, bundled as inline SVG in a single file (see the [icon reference](../../reference/icons.md)).
- **Fonts**: Josefin Sans for titles and Outfit for everything else.
- **Pages**: the page inventory and the flows between pages live in the [feature inventory](../../contributor/ux/features.md) and the [user journeys](../../contributor/ux/user-journeys/index.md); the design export lives in `design/`.

## Consequences

- **Positive**: no client router; real URLs, so back, forward and deep links work; small per-page scripts; pages fail independently; the Figma-to-HTML handoff is direct.
- **Negative**: a full reload on every navigation; each page fetches its own data again; Alpine has a smaller ecosystem than React.
- **Neutral**: a charting library, if needed, is loaded only on the pages that use it; a new page follows the same pattern.
