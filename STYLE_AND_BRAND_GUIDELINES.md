# HELibTech Style and Brand Guidelines

These guidelines define the visual identity, UI conventions, and editorial standards for **HELibTech** (Higher Education Library Technology). They are aligned with our sister site **Public Library Technology** and designed to keep the site cohesive, accessible, and lightweight while respecting the underlying **Just the Docs** Jekyll theme.

An interactive live preview of these tokens and components is also available at [`style-guide.md`](style-guide.md) (`/style-guide/`).

---

## 1. Brand Identity & Voice

- **Mission**: A starting point for anyone interested in library technology in Higher Education, with a primary focus on UK HE.
- **Tone of voice**:
  - Clear, practical, and informative.
  - Community-focused and impartial (avoid promotional language; note where product descriptions draw from vendor or third-party sources).
  - Plain English, explaining sector acronyms on first use (e.g. *Library Management System (LMS)*, *Open Educational Resources (OER)*).
- **British spelling**: Use UK spelling (*organisation*, *programme*, *cataloguing*, *digitisation*, *procurement*).
- **Licensing**: Original HELibTech content is licensed under **CC0 1.0 Universal** (public domain). Third-party content linked from the site retains its own terms.

---

## 2. Logo Usage

- **Primary logo**: [logo-no-background.svg](assets/images/logo-no-background.svg) (PNG fallback: [logo-no-background.png](assets/images/logo-no-background.png)).
- **Backgrounds**: Always place the primary logo on a clean white (`#ffffff`) or very light neutral (`#f8fafc`) background so both the blue and slate wordmarks remain legible.
- **Proportion & clear space**: Never stretch, recolour, or add drop shadows to the logo. Leave generous breathing room around it.

---

## 3. Colour Palette

All brand colours are derived from the HELibTech logo and `just-the-docs` (`light` scheme) and are defined as CSS custom properties in [`_sass/custom/custom.scss`](_sass/custom/custom.scss).

| Token | Hex | Role |
| --- | --- | --- |
| `--hlt-brand` | `#1565c0` | Primary brand colour: links, active nav text, tag pill accents, primary buttons, blockquote borders, focus rings |
| `--hlt-ink` | `#0f172a` | Headings and high-contrast body text |
| `--hlt-muted` | `#475569` | Secondary text, footer copy, dates, table headers, select controls |
| `--hlt-surface` | `#f8fafc` | Light surface for sidebar, metatag card, blockquotes, and table/list row hover |
| `--hlt-surface-alt` | `#f1f5f9` | Sidebar navigation item hover background |
| `--hlt-border` | `#e2e8f0` | Hairline dividers, sidebar/header borders, table row dividers, card borders |

### Contrast & Accessibility
- `#1565c0` on `#ffffff` and `#0f172a` / `#475569` on `#ffffff` and `#f8fafc` meet WCAG 2.2 AA contrast requirements.
- All interactive elements (`a`, `button`, `select`, `input`) retain a visible `:focus-visible` outline (`2px solid var(--hlt-brand)`).

---

## 4. Typography & Sustainability

- **Font stack**: System UI sans-serif (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`) for fast loading and zero third-party font requests, supporting the site's Website Carbon Badge.
- **Line height & scale**: `1.65` body line-height; `2rem` `h1`; tightened heading letter-spacing (`-0.015em`); `h2` includes a subtle bottom border (`--hlt-border`) to separate sections clearly.
- **Heading hierarchy**:
  - One `#` (`h1`) per page for the main page heading.
  - Use `##` (`h2`) for major sections and `###` (`h3`) for subtopics, products, or resource entries.
  - Use **sentence case** for page titles and headings, except for proper nouns or established acronyms (e.g. `Open Educational Resources`).

---

## 5. Theme & UI Components

The site uses `just-the-docs` (`0.12.0`, `color_scheme: light`). Customisations in `_sass/custom/custom.scss` enhance the theme without fighting its layout:

- **Sidebar navigation**: Top-level topic sections are ordered alphabetically using integer `nav_order` values, with `has_children: true`. Logical dividers separate News, HELibTech resources/directories, Topic areas, and About our sponsors. Child pages set `parent` to match the parent page's `title` exactly.
- **Links**: Override Just the Docs's default purple hover/gradient underline with `--hlt-brand` and a soft `color-mix` underline.
- **Dated listings**: News and Webinars render via [`_includes/components/date_sorted_pages.html`](_includes/components/date_sorted_pages.html) using the two-column `.dated-list` grid.
- **Metatags**: Rendered automatically at the bottom of `layout: enhanced` pages as pill badges inside `.metatags` using a soft tint of `--hlt-brand` that fills on hover. Reuse existing tags from `_metatags/` wherever possible.
- **Blockquotes / Synopses**: Styled with a `--hlt-brand` left border and `--hlt-surface` background.
- **Tables**: Clean borderless layout with hairline row dividers (`--hlt-border`) and `--hlt-surface` hover states.
- **Callouts**: `synopsis` callout uses `just-the-docs` yellow (`_config.yml`).

---

## 6. Editorial & Content Conventions

- **Frontmatter**: Standard content pages use `layout: enhanced`, `published: true`, `has_children`, `nav_order`, and `tags`.
- **Dates**: Use `D Month YYYY` in prose (e.g. `**Section updated October 2024**`) and `YYYY-MM-DD` in front matter.
- **Links**: Use descriptive link text (never "click here"). Always provide meaningful `alt` text for charts, diagrams, and logos.
- **CMS alignment**: Whenever a new top-level section is added, also register its index page and folder collection in [`admin/config.yml`](admin/config.yml).
