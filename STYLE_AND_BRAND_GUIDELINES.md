# HELibTech Style and Brand Guidelines

These guidelines define the visual identity, UI conventions, and editorial standards for **HELibTech** (Higher Education Library Technology). They are designed to keep the site cohesive, accessible, and lightweight while respecting the underlying **Just the Docs** Jekyll theme.

## 1. Brand Identity & Voice

- **Mission**: A starting point for anyone interested in library technology in Higher Education, with a primary focus on UK HE.
- **Tone of voice**:
  - Clear, practical, and informative.
  - Community-focused and impartial (avoid promotional language; note where product descriptions draw from vendor or third-party sources).
  - Plain English, explaining sector acronyms on first use (e.g. *Library Management System (LMS)*, *Open Educational Resources (OER)*).
- **Licensing**: Original HELibTech content is licensed under **CC0 1.0 Universal** (public domain). Third-party content linked from the site retains its own terms.

## 2. Logo Usage

- **Primary logo**: [logo-no-background.svg](assets/images/logo-no-background.svg) (PNG fallback: [logo-no-background.png](assets/images/logo-no-background.png)).
- **Backgrounds**: Always place the primary logo on a clean white (`#ffffff`) or very light neutral (`#f5f6fa`) background so both the blue and slate wordmarks remain legible.
- **Proportion & clear space**: Never stretch, recolour, or add drop shadows to the logo. Leave generous breathing room around it.

## 3. Colour Palette

All brand colours are derived from the HELibTech logo and `just-the-docs` (`light` scheme) and are defined as SCSS variables in [`_sass/custom/custom.scss`](_sass/custom/custom.scss).

| Token | Hex | Role |
| --- | --- | --- |
| `$helib-blue` | `#1565c0` | Primary brand colour: links, active nav accent, tag pills, primary buttons, blockquote borders, focus rings |
| `$helib-blue-dark` | `#0d47a1` | Hover and active states for links, buttons, and tag pills |
| `$helib-blue-tint` | `#eef4fc` | Soft highlight: active sidebar item background, table headers, `h1` underline |
| `$helib-blue-border` | `#d0e2f7` | Subtle accent borders (e.g. table header dividers) |
| `$helib-slate` | `#5c5962` | Secondary text, footer copy, select controls (matches logo subtitle) |
| `$helib-ink` | `#2c2a30` | Headings and high-contrast body text |
| `$helib-surface` | `#f5f6fa` | Light surface for metatag cards, blockquotes, table rows, and nav hover |
| `$helib-border` | `#e4e6ed` | Subtle dividers and container borders |

### Contrast & Accessibility
- `#1565c0` on `#ffffff` and `#ffffff` on `#1565c0` both exceed WCAG AA contrast requirements for normal text.
- All interactive elements (`a`, `button`, `select`, `input`) must retain a visible `:focus-visible` outline (`2px solid #1565c0`).

## 4. Typography & Sustainability

- **Font stack**: Use the default `just-the-docs` system sans-serif font stack. Avoid adding external web fonts so page weight and energy usage remain low (supporting the site's Website Carbon Badge).
- **Heading hierarchy**:
  - One `#` (`h1`) per page for the main page heading.
  - Use `##` (`h2`) for major sections and `###` (`h3`) for subtopics, products, or resource entries.
  - Use **sentence case** for page titles and headings (e.g. `Artificial intelligence - market overview`), except for proper nouns or established acronyms (e.g. `Open Educational Resources`).

## 5. Theme & UI Components

The site uses `just-the-docs` (`0.12.0`, `color_scheme: light`). Customisations in `_sass/custom/custom.scss` should enhance the theme:

- **Sidebar navigation**: Top-level topic sections are ordered alphabetically using integer `nav_order` values, with `has_children: true`. Child pages set `parent` to match the parent page's `title` exactly.
- **Metatags**: Rendered automatically at the bottom of `layout: enhanced` pages as pill badges inside `.metatags`. Reuse existing tags from `_metatags/` wherever possible.
- **Blockquotes / Synopses**: Styled with a `#1565c0` left border and `#f5f6fa` background for quotes and summaries.
- **Tables**: Wrapped in `.table-wrapper` with a light `#e4e6ed` border and `#eef4fc` header row.
- **Callouts**: `synopsis` callout uses `just-the-docs` yellow (`_config.yml`).

## 6. Editorial & Content Conventions

- **Frontmatter**: Standard content pages use `layout: enhanced`, `published: true`, `has_children`, `nav_order`, and `tags`.
- **Freshness stamps**: Include `**Section updated Month YYYY**` at the bottom of overview and section pages when substantially updated.
- **Links**: Use descriptive link text (never "click here"). Always provide meaningful `alt` text for charts, diagrams, and logos.
- **CMS alignment**: Whenever a new top-level section is added, also register its index page and folder collection in [`admin/config.yml`](admin/config.yml).
