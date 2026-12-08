---
title: Style guide
layout: enhanced
nav_exclude: true
search_exclude: true
published: true
---

# Style guide

Design tokens, components and writing conventions used on **HELibTech**, built on Just the Docs.

## Colours

The primary brand colour (`#1565c0`, from the HELibTech logo) is paired with high-contrast slate neutrals for accessible reading (WCAG 2.2 AA).

<div class="sg-swatches">
  <div class="sg-swatch">
    <div class="sg-swatch-colour" style="background: #1565c0;"></div>
    <div class="sg-swatch-meta"><strong>Brand</strong><code>--hlt-brand (#1565c0)</code></div>
  </div>
  <div class="sg-swatch">
    <div class="sg-swatch-colour" style="background: #0f172a;"></div>
    <div class="sg-swatch-meta"><strong>Ink</strong><code>--hlt-ink (#0f172a)</code></div>
  </div>
  <div class="sg-swatch">
    <div class="sg-swatch-colour" style="background: #475569;"></div>
    <div class="sg-swatch-meta"><strong>Muted text</strong><code>--hlt-muted (#475569)</code></div>
  </div>
  <div class="sg-swatch">
    <div class="sg-swatch-colour" style="background: #f8fafc;"></div>
    <div class="sg-swatch-meta"><strong>Surface</strong><code>--hlt-surface (#f8fafc)</code></div>
  </div>
  <div class="sg-swatch">
    <div class="sg-swatch-colour" style="background: #e2e8f0;"></div>
    <div class="sg-swatch-meta"><strong>Border</strong><code>--hlt-border (#e2e8f0)</code></div>
  </div>
</div>

## Typography

- **Font stack**: System UI sans-serif (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`) for fast loading and zero third-party font requests.
- **Line height**: `1.65` on body copy for comfortable long-form reading.
- **Headings**: Tightened tracking (`-0.015em`); `h2` includes a subtle bottom rule (`--hlt-border`) to separate sections clearly.

### Example heading hierarchy

> Blockquotes use a left brand accent bar on a `--hlt-surface` background.

## Tables

Tables use a clean, borderless design with hairline row dividers and subtle row hover highlighting.

| Column | Example | Notes |
| --- | --- | --- |
| Supplier | Open Fifth | Formerly PTFS Europe |
| System | Koha | Open source LMS |

## Tags

Metatags render inside `.metatags` as pill badges using a soft tint of `--hlt-brand` that fills on hover:

<div class="metatags">
  <p class="label"><a href="#tags">Open Educational Resources (OER)</a></p>
  <p class="label"><a href="#tags">Artificial Intelligence</a></p>
  <p class="label"><a href="#tags">Discovery</a></p>
</div>
