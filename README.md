# North

A business-intelligence practice for growth-stage and mid-market companies.

This repository holds everything for the North practice — the public website, the internal GTM package, the brand identity, and the source content that drives both.

## Repository structure

```
north/
├── README.md                    ← you are here
├── site/
│   └── index.html               ← public homepage (locked v7)
├── internal/
│   ├── styles.css               ← shared styles for the internal site
│   ├── index.html               ← internal site overview
│   └── 01-sales-bible.html      ← the Sales Bible (complete)
├── content/
│   └── internal/
│       └── 01-sales-bible.md    ← markdown source for the bible
└── assets/                      ← logos, fonts, images (to be added)
```

## What's done

- **Public homepage** (`site/index.html`) — the v7 locked homepage with all positioning, copy, and visual identity decisions baked in. Open in a browser to view.
- **Internal site shell** (`internal/`) — a separate site for the sales team, distinct from the public homepage, password-protectable when deployed.
- **The Sales Bible** (`internal/01-sales-bible.html` and `content/internal/01-sales-bible.md`) — the soul of the practice in one document, complete and ready for review.

## What's stubbed

The following GTM documents are listed in the internal sidebar as `· draft` — to be drafted in priority order:

**Foundations**
- Voice & Vocabulary guide

**Targets**
- ICP Cards (per tier × industry)
- Pricing Anchors

**Conversations**
- Pre-call form
- 30-minute call playbook
- Three Hardest Questions question bank
- Working session output template

**Engagement**
- Service detail pages (one per tier)
- SOW templates
- MSA template
- Pricing Strategy document
- Objection Handling playbook

## How to view

### Local

Open the HTML files directly in any modern browser:

```bash
# Public homepage
open site/index.html

# Internal site overview
open internal/index.html

# Sales Bible
open internal/01-sales-bible.html
```

### Deploy (when ready)

The site is plain static HTML/CSS — deploys anywhere. Recommended:

- **Public site** → Vercel, Netlify, or Cloudflare Pages (free tier handles initial traffic)
- **Internal site** → same hosts, with basic auth or password protection enabled

The internal site should never be indexed. Add `Disallow: /internal/` to `robots.txt` and use noindex headers on the internal subdomain.

## How to edit

Two paths depending on what you're changing:

**Editing copy** — change the markdown file in `content/internal/`. Regenerate the corresponding HTML by hand for now (we'll add a build script when there are more documents).

**Editing visual design** — change `internal/styles.css`. The public homepage has its own embedded styles in `site/index.html`.

When North gets a real designer/developer, this structure converts cleanly to a static site generator (Astro, Eleventy, Next.js) without restructuring content.

## Brand fundamentals

**Practice name:** North (placeholder, pending trademark search)
**Domain assumed:** north.studio
**Colors:**
- Bone background: `#F2EFE8`
- Off-black text: `#1A1816`
- Burnt orange accent: `#C2410C`
**Typography:**
- Headlines: Fraunces (serving as Tiempos Headline stand-in)
- Body: Inter
- Metadata: JetBrains Mono

## Voice principles

Three voices appear in everything we write:

- **Black** — information, plain business vocabulary, no jargon
- **Italic gray** — the buyer's voice, in their own words
- **Orange** — the turn, the reframe, the resolution. Always closes a thought, never decorates one.

## Status & next steps

- Phase 1 (minimum viable GTM package): 1 of 10 documents complete
- Phase 2 (operational): not started
- Phase 3 (optimization): not started

Next priority: ICP Cards, then Pricing Anchors, then the 30-minute Call Playbook.

---

*Internal repository. Confidential.*
