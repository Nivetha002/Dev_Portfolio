# Nivetha — Portfolio

A single-page portfolio site for Nivetha, Flutter & Mobile Application Developer.

## Design concept

The visual language is a "ledger / production-log" theme, drawn from her actual
work building POS, billing, and inventory-reporting systems: pale green
printout-style background, dotted invoice-style leader lines for stats, and a
rust-red accent used the way a ledger uses red ink for totals.

## Tech

- Plain HTML, CSS, and vanilla JS — no build step, no dependencies
- Fonts: Space Grotesk (headings/body) + IBM Plex Mono (numbers, labels, tags),
  loaded from Google Fonts
- Fully responsive (mobile menu below 820px), keyboard-focusable, and respects
  `prefers-reduced-motion`

## Files

- `index.html` — the entire site (structure, styles, and script in one file)

## Running locally

No install needed. Just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploying

Works on any static host, e.g.:

- **GitHub Pages**: push `index.html` to a repo, enable Pages on the `main` branch
- **Netlify / Vercel**: drag-and-drop the file or connect the repo
- Any web server: just copy `index.html` to the document root

## Editing

- Content lives directly in the HTML — update text, project bullets, and links
  in place
- Colors, fonts, and spacing are all defined as CSS custom properties at the
  top of the `<style>` block (`:root`), so a palette or type change only needs
  edits in one place
- Nav links use `#id` anchors matching each `<section id="...">` — add a new
  section and a matching nav link to extend the page
