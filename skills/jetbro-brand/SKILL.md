---
name: jetbro-brand
description: Jetbro's brand guidelines (colors, typography, logo, accent line, print layout) for documents and artifacts that represent Jetbro. Use when creating or restyling a formatted deliverable that goes out as Jetbro's own, such as a proposal, scope PDF, report, slide deck, letterhead, one-pager or HTML artifact, or when the user asks for Jetbro branding. Do NOT use for a client's product UI, app code, or client-branded material, even when Jetbro is building it, and not for plain markdown.
user-invocable: true
---

# /jetbro-brand: make it look like Jetbro

## First: is this Jetbro speaking?

The brand applies to documents and artifacts that **represent Jetbro**: proposals, scope
PDFs, reports, decks, letterheads, and shareable pages that Jetbro presents as its own.

It never replaces a client's brand. Do not apply it to:

- a client's product: its screens, components, emails, or the PDFs it generates
- anything presented under the client's name, even if Jetbro is making it
- plain markdown (READMEs, issues, PRDs, notes)

Working in a client repo does not settle it either way. A scope document from Jetbro *to*
the client is Jetbro's; a page in the client's app is the client's. If it is unclear whose
name the piece goes out under, ask before styling it.

## Using the assets

Both files live in this skill's folder:

- `${CLAUDE_SKILL_DIR}/assets/tokens.css`: CSS custom properties, the accent line class, print rules
- `${CLAUDE_SKILL_DIR}/assets/logo.svg`: the logo

**The output must not point back at this folder**, because that path only exists on this
machine. For a single-file document or artifact, inline the CSS in a `<style>` block and the
SVG in the markup. For a multi-file project, copy both files in and reference the copies.

For formats without CSS (slides, Word), use the values below directly.

## Colors

| Name | Hex | Token | Usage |
|------|-----|-------|-------|
| Accent | `#c45a32` | `--jetbro-accent` | Links, highlights, accent line, call-to-action elements |
| Accent Light | `#d97b4a` | `--jetbro-accent-light` | Gradient endpoint only, never standalone |
| Text | `#1a1a1a` | `--jetbro-text` | Primary text, headings, logo fill |
| Secondary | `#4a4a4a` | `--jetbro-secondary` | Subtitles, labels, secondary text |
| Muted | `#7a7a7a` | `--jetbro-muted` | Metadata, captions, fine print |
| Background | `#ffffff` | `--jetbro-bg` | Page background |

## Typography

| Font | Role | Weights | Token | Fallback |
|------|------|---------|-------|----------|
| **Bricolage Grotesque** | Display, headings | 400, 600, 700 | `--jetbro-font-display` | `'Helvetica Neue', 'Arial', sans-serif` |
| **Outfit** | Body text | 300, 400, 500, 600 | `--jetbro-font-body` | `'Helvetica Neue', 'Arial', sans-serif` |
| **Space Mono** | Code, data, numbers | 400, 700 | `--jetbro-font-mono` | `'Courier New', monospace` |

`tokens.css` names the fonts but does not load them. Add this to `<head>`:

```html
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@400;600;700&family=Outfit:wght@300;400;500;600&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
```

If the destination blocks external requests, embed the fonts or accept the fallbacks, and
tell the user which one they got.

## Logo

- The SVG uses `fill="currentColor"`, so **inline it** to inherit the text color. Loaded
  through `<img>` it always renders black.
- Minimum display height: 14px in small contexts like cards, 28px for standard or letterhead use.
- No container or border. Place it directly on white or a light background.
- On a dark background, set the parent's text color to white.
- Never redraw, recolor with the accent, or stretch it.

## Accent line

The signature separator. Use it after headers and between major sections, always the full
width of the content area:

```html
<hr class="jetbro-accent-line">
```

The class comes from `tokens.css`. If you rewrite it by hand, keep its `@media print` rule:
print engines strip gradient backgrounds, and without the solid fallback the line can print
as a black bar.

## Print layout (A4)

- Page margins: 20mm sides, 15 to 20mm top
- Content font size: 9.5 to 11pt, line height 1.5 to 1.7
- Company name in headers: 10px, uppercase, letter-spacing 3px, color `#4a4a4a`

## Design principles

- Minimal and clean: generous whitespace, no heavy borders.
- Use the accent sparingly (links, accent line, the occasional highlight), never as a large filled area.
- Tables use thin borders (`#ddd` or `#eee`), not bold rules.
- Space Mono for amounts, codes and IDs.
- Left-align most content; right-align addresses and amounts.

## Before you hand it over

Render it and look. Check that the logo shows, the fonts loaded, and, for a PDF, that the
accent line is orange and no heading is stranded at the bottom of a page.

The Jetbro name and logo are not covered by this repo's MIT license.
