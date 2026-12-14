---
name: html-comms
description: Use this skill when the user wants a plan, spec, write-up, findings, summary, report, comparison or set of UI mocks presented as readable HTML, or if they mention "HTML" with no additional context.
---

# HTML Comms

Use this skill when the user wants a plan, spec, write-up, findings, summary, report, comparison, or set of UI mocks presented as readable HTML. Do not use it for HTML that ships as part of the product.

## Styling and delivery

Inside T3 Code, render inline via `html_preview` then `html_render` using its theme CSS variables (`--foreground`, `--muted`, `--border`, `--card`, `--chart-1..6`, `--font-sans`, `--font-mono`), a transparent page background, and no outer card or border. Never link a local file path in chat or write scratch HTML into the repo.

Outside T3 Code, create one self-contained HTML file. Default to true black (`#000`), white primary text, and dark gray only for secondary surfaces or accents.

## Document

Write it like a spec rather than a landing page: dense, clear, mobile-readable with a responsive viewport and no fixed-width layout, and free of hero banners, decorative chrome, marketing voice, or em dashes. Use semantic HTML, inline CSS, inline SVG, and HTTPS or data-URL images. Add an inline classic script only when interactivity helps get a point across, and keep pages useful without JavaScript.

Never include external or module scripts, inline event handlers, `javascript:` URLs, forms, frames, embeds, objects, applets, meta refresh, linked stylesheets, secrets, private URLs, or local filesystem paths.

## UI Mocks

When the user asks for UI or there is an implicit visual UX change, offer real rendered variants labeled `A`, `B`, `C`, ... side-by-side for direct comparison rather than text descriptions. Match the target product's real chrome when mocking an existing surface (such as Slack) instead of forcing dark spec styling, and keep one file across iterations.

Skip browser verification for static write-ups, but always check interactive JS canvases, controls, or coordinate overlays (`html_preview` or browser) before sharing.
